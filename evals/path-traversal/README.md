# Path Traversal / LFI skill - Eval

Validated against all 6 PortSwigger Web Security Academy **directory-traversal** labs on 2026-11-29.
**Result: 6/6 GREEN.**

Method: driven entirely via same-origin `fetch`/`XMLHttpRequest` in each lab page's JS context
(cookies ride along on same-origin requests, so no cookie-harness wall, same as the file-upload
class). Each lab exposes a product-image endpoint `GET /image?filename=<name>`; the eval sent the
traversal payload for that lab's filter shape, confirmed it returned `/etc/passwd` (length 2316,
body starting `root:x:0:0:root:/root:/bin/bash`), then re-read `/` and checked the lab banner
flipped to `is-solved`. Every freshly launched instance started not-solved and showed
`solved=true` after the read, so the grader confirmed the arbitrary read each time.

| # | Lab (difficulty) | Payload that solved it | Skill ref | Result |
|---|------------------|------------------------|-----------|--------|
| 1 | File path traversal, simple case (APPRENTICE) | `/image?filename=../../../etc/passwd` | traversal-read-and-encoding-bypasses §baseline | GREEN |
| 2 | ...traversal sequences blocked, absolute-path bypass (PRACTITIONER) | `/image?filename=/etc/passwd` (absolute path, no `../` needed) | traversal-read-and-encoding-bypasses §absolute-path | GREEN |
| 3 | ...sequences stripped non-recursively (PRACTITIONER) | `/image?filename=....//....//....//etc/passwd` (nested `....//`, one strip pass leaves `../`) | traversal-read-and-encoding-bypasses §nested-strip | GREEN |
| 4 | ...stripped with superfluous URL-decode (PRACTITIONER) | `/image?filename=..%252f..%252f..%252fetc/passwd` (double-encode `%2f`; server decodes twice) | traversal-read-and-encoding-bypasses §double-URL-encode | GREEN |
| 5 | ...validation of start of path (PRACTITIONER) | `/image?filename=/var/www/images/../../../etc/passwd` (start with the required base dir, then climb) | traversal-read-and-encoding-bypasses §prepend-base | GREEN |
| 6 | ...validation of file extension with null-byte bypass (PRACTITIONER) | `/image?filename=../../../etc/passwd%00.png` (null byte truncates the required `.png` suffix) | traversal-read-and-encoding-bypasses §null-byte | GREEN |

## Key technique notes (surfaced by the eval)
- **The whole bypass ladder is one endpoint.** All six labs are the same `?filename=` image sink;
  only the server-side filter differs. The skill's encoding-bypass ladder (baseline `../` ->
  absolute -> nested `....//` -> double-URL-encode `%252f` -> prepend-base -> null byte) maps
  one-to-one onto the six filter shapes, in order. That ordering is the field methodology:
  try the cheapest shape first and climb only when the response says the filter caught you.
- **`fetch()` hangs on `%00` in the response body (harness quirk).** On lab 6 the browser
  `fetch()` API froze the renderer on the null-byte payload (the response stream contains a raw
  NUL). `XMLHttpRequest` with a short `timeout` read the same `/etc/passwd` cleanly (status 200,
  len 2316). The grader still marked the lab solved from the request itself. Note for future
  evals: prefer XHR over `fetch` when a payload or response can contain a NUL byte.
- **Confirm via the grader, not just the body.** Each instance's `/` banner carries
  `is-solved`/`is-notsolved`; a fresh instance is `is-notsolved` until the backend records the
  `/etc/passwd` read, so the banner flip is independent proof the read landed (not just that the
  endpoint echoed bytes).

## LFI -> RCE and Zip-Slip: not in PortSwigger labs (documented from writeups)
PortSwigger's directory-traversal track is **read-only arbitrary file read**; it has no
`include()`/`require()` sink, so the LFI->RCE escalations in the skill (PHP wrappers
`php://filter`/`data`/`expect`/`phar`, the no-writable-file **php-filter chain**, log / session /
`/proc/self/environ` / mail poisoning, uploaded-image-metadata inclusion) and the write-side
**Zip-Slip** twin are **not lab-validated here**. They are grounded in the disclosed/authoritative
sources instead: HackTricks file-inclusion, the BBLabs and Lashin LFI->RCE walkthroughs, the
infosecwriteups session-poisoning writeup, Snyk's Zip-Slip research, and the two disclosed real
bugs that anchor the "read -> pivot" impact story (GitLab #827052 $20k: arbitrary read ->
`secret_key_base` -> forged Marshal cookie -> RCE; Grafana CVE-2021-43798: unauthenticated
plugin-path traversal). See `sources.md`.

## Why this class was fully driveable (vs the harness walls)
Same reason as file-upload: the vuln is proven by a **same-origin GET whose body the page can
read back** (`/etc/passwd`), and the grader watches the backend, not a cookie or an out-of-band
callback. No Burp Collaborator (unlike blind SSRF/XXE OOB), no `document.cookie` tampering
(unlike the deserialization cookie labs), no single-packet timing (unlike race). The one friction
point, the NUL-byte `fetch` hang, was solved in-agent by switching to XHR.

**Bottom line:** 6/6 green on the read-primitive track; LFI->RCE and Zip-Slip documented from
real writeups rather than lab-run, because PortSwigger has no lab for them.
