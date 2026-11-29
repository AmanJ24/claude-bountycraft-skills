---
name: path-traversal
description: Use when user input reaches a filesystem path - a file/page/template/download/view/include parameter, an avatar or document fetched by name, a "load this file" or report/export endpoint, a static-asset route scoped by a path segment, or a feature that extracts an uploaded archive. Covers directory traversal (reading arbitrary files with ../ and its encoding bypasses - absolute path, nested ....//, URL and double-URL-encoding %2e%2e%2f/%252e, UTF-8 overlong, null byte, prepend-base), Local File Inclusion (LFI, where the path reaches an include()/require() sink so the file is executed), escalating LFI to RCE (PHP wrappers php://filter/data/expect/input/phar/zip, the no-writable-file php-filter chain, log poisoning, PHP session poisoning, /proc/self/environ, mail poisoning, uploaded-file metadata inclusion), reading framework secrets to pivot to deserialization/cookie RCE, and the write-side twin Zip-Slip (archive-extraction traversal). Research/methodology only: it does not send requests to live targets.
---

# Path Traversal / Local File Inclusion

Synthesized from ~15 writeups and references (the PortSwigger directory-traversal topic and its 6 labs, HackTricks file-inclusion, the BBLabs LFI guide, Mostafa Lashin's and an infosecwriteups LFI->RCE walkthrough, Wordfence's WordPress-LFI methodology, PayloadsAllTheThings/OWASP, Snyk's Zip-Slip research, and disclosed findings: GitLab's $20k UploadsRewriter arbitrary-read-to-RCE and Grafana's unauthenticated CVE-2021-43798 plugin-path traversal). Every pattern traces to `sources.md`.

**The one idea:** a user-controlled string reaches a **filesystem path**, and the application does something with that path:
- **reads** it -> **directory traversal**: `../` climbs out of the intended directory and you read arbitrary files (source, credentials, `/etc/passwd`, cloud secrets);
- **includes/executes** it (`include`/`require` in PHP) -> **LFI**: the file is *run*, not just read, which is a path to RCE;
- **extracts an archive into** it -> **Zip-Slip**: a `../` in an archive entry name *writes* a file outside the target directory -> overwrite -> RCE.

Exploitation is always: **find the path sink -> escape/abuse the path -> prove impact with the smallest safe read (or write)**. Almost every defense is a filter on `../`, and almost every filter is bypassable by encoding or shape (absolute path, nested `....//`, URL/double-URL-encoding, UTF-8 overlong, null byte, prepend-the-base). Once you can read, the *value* of the bug is the app's **own secrets** - a framework signing key or DB config read via traversal is the pivot from "info disclosure" to account takeover or RCE (GitLab: file read -> `secret_key_base` -> forged Marshal cookie -> RCE). Once you can *include*, the file executes, so LFI escalates to RCE via wrappers, a no-file php-filter chain, or by poisoning a server-written file (log, session, `/proc/self/environ`, mail, an uploaded image's metadata) and including it.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Traversal/LFI reaches real files and real secrets - prove it with one benign marker file (`/etc/passwd`, `win.ini`) and, to show impact, the app's *own* config secret; never exfiltrate other users' data, never read `/etc/shadow` or private keys beyond proving the path, and for LFI->RCE run one benign command (`id`) on a sanctioned target only. Delete anything you write (zip-slip test files, poisoned logs where possible). See `../../CLAUDE.md`.

**Scope boundary:** this skill is the path primitive - getting a file read, included, or written. The **web-shell payload** you drop (obfuscation, WAF function rotation) is the `os-command-injection` skill. The **phar:// / secret_key_base gadget chain** itself is the `insecure-deserialization` skill (here it's the *route in*). **SSRF via `file://`/URL fetchers** is the `ssrf` skill; **XXE `file://` read** is the `xxe` skill. **File upload** is the mirror write->RCE bug (`file-upload` skill) and is frequently chained with LFI (upload an image shell, include it).

## 1. Recognize it

A path sink is anywhere user input becomes part of a filename or path. Tells:
- **A path-shaped parameter**: `?file= ?page= ?include= ?inc= ?path= ?dir= ?view= ?template= ?doc= ?document= ?download= ?content= ?lang= ?folder= ?root= ?pg= ?cat= ?action= ?board= ?show= ?site= ?type= ?layout= ?conf=` (HackTricks top-25). A value that looks like a filename (`home.html`, `about`, `en.php`) is the strongest signal.
- **A static-asset route scoped by a segment**: `/public/plugins/<id>/<file>`, `/static/`, `/assets/`, `/download?f=`, `/images/<name>` - the `<id>`/prefix just needs to be valid (Grafana: any installed plugin).
- **A file-copy / move / rename / import** feature where part of a *parsed reference* is a filename (GitLab UploadsRewriter) - traversal hides here, not only in direct download params.
- **An archive upload that is extracted server-side** (backup/theme/plugin/import) -> Zip-Slip (write-side).

Decide which behavior the sink has: does it return file *contents* (read -> traversal), does the included file *execute* (PHP `include` -> LFI), or does it *extract* an archive (write -> zip-slip)?

## 2. Where it hides

Full catalogue in `references/recognizing-and-surfaces.md`.
- Image/avatar/document loaders; PDF/report/export/download endpoints.
- Template/theme/language/skin selectors (`?template=`, `?lang=`).
- CMS plugin/theme code (`include($_GET[...])`) - a recurring monthly LFI source (Wordfence).
- Static-asset routes scoped by a path segment (Grafana class).
- File copy/move/rename/import features with a parsed filename reference.
- Archive-extraction (zip/tar/jar/war/apk) import features -> Zip-Slip.
- URL fetchers with `file://` (cross-ref ssrf), XML parsers with `file://` (cross-ref xxe).

## 3. Test methodology

Find the sink -> read a marker -> bypass filters -> (LFI) escalate -> prove safely.

1. **Confirm the read** (notes 01, 04): submit `../../../../etc/passwd` (Unix) / `..\..\..\windows\win.ini` (Windows). `root:x:0:0:` in the response = traversal confirmed. Also probe `....//....//` and `%2e%2e%2f` in the same first pass.
2. **Bypass the filter** (notes 01, 04, 08): match the bypass to the layer - absolute path; nested `....//`/`.../.../`; URL `%2e%2e%2f` / `..%2f`; double-encode `%252e%252e%252f` (go-to WAF bypass); UTF-8 overlong `..%c0%af`; null byte `../../etc/passwd%00.png`; prepend the base dir; long-path `/././.`x4096. See `references/traversal-read-and-encoding-bypasses.md`.
3. **Decide read vs include** (note 02): if the included file *executes* (PHP `include`), it's LFI. Read source first with `php://filter/convert.base64-encode/resource=index.php` to find the pivot and more bugs. See `references/lfi-wrappers-and-sinks.md`.
4. **Escalate LFI -> RCE** (notes 02, 03, 04, 05): wrappers (`data://`, `expect://`, `php://input`, `phar://` deserialization, `zip://`), the no-file **php-filter chain**, or write-then-include (log poisoning, PHP session file, `/proc/self/environ`, SSH auth.log, mail, uploaded-image metadata). See `references/lfi-to-rce-poisoning-and-filterchain.md`.
5. **Pivot a read to higher impact** (note 11): read the app's own secrets - framework signing key (`secret_key_base`/`secrets.yml`/Django `SECRET_KEY`), DB config (`wp-config.php`, `defaults.ini`, `.env`), `grafana.db` - and chain to forged-cookie/deserialization RCE or credential reuse.
6. **Write-side** (note 16): for archive extraction, upload an archive with a `../` entry name writing a web-shell/cron/ssh-key, and show it lands outside the target dir.
7. **Prove safely**: one marker file, then one app-secret read (redacted), or one `id` for RCE. Delete test artifacts.

## 4. Known bypass / evasion patterns

Summary; full lists in the references.
- **`../` blacklist** -> absolute path, nested `....//`, mixed `..././`, URL/double-URL-encode, UTF-8 overlong, backslash on Windows.
- **Single-decode WAF** -> double-encode `%252e%252e%252f` (regex sees `%2e%2e%2f`, app decodes again).
- **Suffix/extension check** (`.png` required) -> null byte `%00.png` (old PHP), or long-path truncation.
- **Base-folder-prefix check** -> prepend the base dir then traverse.
- **Router collapses raw `/`** -> URL-encode the slashes (`..%2f`, Grafana).
- **Language quirks** -> Python `os.path.join(base, "/etc/passwd")` discards the base (absolute path wins); Java traversal to a *directory* returns a listing; Node/Bun `//` path-normalization desync bypasses `startsWith("/admin")` string checks.
- **"It only includes, doesn't print"** -> `php://filter/convert.base64-encode` to read source anyway.
- **No writable file for LFI->RCE** -> the `convert.iconv` php-filter chain generates the payload from nothing.

## 5. Common false positives

- **A reflected `../` that is canonicalized** - if the server resolves and verifies the path stays under the base dir, your `../` is normalized away and you only ever read intended files. Confirm you actually reached a file *outside* the base (a known OS file), not just that the parameter echoes.
- **Read vs execute confusion** (eval learning, cross-skill): a file served from a non-executable location is returned as *raw source*; your marker string appears in the response but the code did not run. For LFI->RCE, confirm execution with a computed marker (e.g. output of `1+1`), not just the literal payload echoed back.
- **Blocked wrappers** - `allow_url_include=Off` disables `data://`/remote include; `expect`/`phar` may be off. A wrapper that errors is not a finding; fall back to `php://filter`/poisoning/filter-chain.
- **404/empty on a valid path** - wrong base-dir depth or OS; adjust `../` count and target an OS-appropriate file before concluding not-vulnerable.
- **"Downloads a file" with a fixed name** - if the filename isn't user-influenced at all, there's no sink.

## 6. Reporting

Lead with proven impact, smallest safe PoC first. Full guidance in `references/prevention-tooling-and-reporting.md`.
- **Show the sink + the escape + a marker read**: the exact request, the parameter, the traversal/encoding used, and a benign file (`/etc/passwd`/`win.ini`) proving you left the intended directory.
- **Then show real impact with the app's own data**: read one config secret (framework key, DB creds) and *redact the value* in the report - state what it unlocks (ATO via forged cookie, DB access, RCE via deserialization) without exercising it against real data. For LFI->RCE, one benign `id`.
- **Reproduction detail**: stack (PHP/Java/Node/Python), the sink, which bypass was needed, whether it's unauthenticated (Grafana-class = higher severity), and the escalation path.
- **Precise fix**: don't pass user input to filesystem APIs; if unavoidable, allowlist values, then **canonicalize and verify the resolved path starts with the base directory** (`getCanonicalPath().startsWith(BASE)`); disable dangerous PHP wrappers and `allow_url_include`; for archives, validate each entry's resolved output path before writing.

## 7. Sources

See `sources.md` for the full list (~15 writeups/references with the extracted-note links).
