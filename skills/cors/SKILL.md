---
name: cors
description: Use when a server decides, from the request's Origin header, whether a cross-origin page may READ its response - any endpoint that returns `Access-Control-Allow-Origin` (especially with `Access-Control-Allow-Credentials: true`), a JSON/REST/GraphQL API that serves session data, API keys, CSRF tokens or PII, an app that trusts its own subdomains or third-party origins, or an internal service reachable from a victim's browser. Covers the full CORS-misconfiguration class: origin reflection (ACAO echoes the request Origin), trusted `null` origin (forged via a sandboxed iframe), weak allowlist / regex bypasses (suffix `evil-target.com`, prefix `target.com.evil.com`, unescaped-dot, underscore and Safari host-splitter characters), trust-all-subdomains chained with a subdomain XSS or subdomain takeover, insecure-protocol trust enabling a TLS/MITM downgrade, the wildcard-plus-credentials reflect workaround, intranet / Private-Network-Access pivots and DNS rebinding, XSSI/JSONP callback reads, and Vary-Origin-missing cache poisoning - exploited by a credentialed `fetch`/XHR that steals the response and exfiltrates it, up to account takeover. Research/methodology only: it does not send requests to live targets.
---

# CORS misconfiguration

Synthesized from ~15 writeups and references (James Kettle's foundational "Exploiting CORS misconfigurations for Bitcoins and bounties", the PortSwigger Academy CORS topic and its 3 labs, Intigriti's advanced guide, the HackTricks CORS-bypass catalogue, PayloadPlayground's exploitation guide, and disclosed findings: Hostinger's 1-click ATO via trusted-subdomain token theft #3081691 and a DoD WordPress `wp-json` CORS user-enumeration #1092125). Every pattern traces to `sources.md`.

**The one idea:** the Same-Origin Policy lets any site *send* a cross-origin request but normally blocks *reading* the response. CORS relaxes that: the server returns `Access-Control-Allow-Origin` (ACAO) to say which origin may read, and `Access-Control-Allow-Credentials: true` (ACAC) to allow that read to carry the victim's cookies/`Authorization`/client cert. A **CORS misconfiguration is any logic that lets an attacker-chosen origin satisfy ACAO on a credentialed, secret-bearing endpoint**, because then a page on the attacker's origin can `fetch(url, {credentials:'include'})` the victim's data and exfiltrate it. Exploitation is always: **find a secret-returning endpoint -> work out how the server decides ACAO -> make your origin satisfy it -> read the credentialed response with `withCredentials` and steal the secret (API key, session token, CSRF token, PII) -> replay it for account takeover.**

`ACAC: true` is the gate: without it the browser won't send credentials, so you'd only read data you could fetch yourself (the one exception is when **network location is the authentication** - an intranet app - where even `ACAO: *` without credentials lets you proxy reads through the victim's browser). The most common misconfiguration, by far, is **reflecting the request Origin** (because CORS can't express a list of origins or `*.sub` wildcards, and `ACAO: *` + `ACAC: true` is forbidden, so developers generate ACAO from the incoming Origin). After reflection come **trusted `null`**, **weak allowlists** (suffix/prefix/regex/parser bypasses), and **trusting a subdomain** that has an XSS or is takeover-able.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. A CORS PoC reads another user's authenticated data, so demonstrate it only on a sanctioned lab/target, read only your own test account's data, and exfiltrate to a sink you control; never read or transmit a real third party's data. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "make the server let my origin READ a credentialed response". The forged **state-changing request** that CORS can also enable (JSON CSRF where you don't need to read the reply) is the `csrf` skill - CORS is NOT a CSRF defense, and a reflect-origin+credentials misconfig additionally lets a credentialed `fetch` read the reply. The **XSS** you pivot through (on a trusted subdomain) is the `xss` skill; here that subdomain is the weak link in a CORS trust. The **server-side authorization** of the secret endpoint, and **replaying the stolen token**, are `access-control`. The **intranet pivot / DNS rebinding** overlaps `ssrf` (victim-browser-as-proxy into internal networks).

## 1. Recognize it

A CORS candidate is any endpoint that (a) returns sensitive data and (b) emits `Access-Control-*` headers derived from the request. Tells, in a response to a request carrying an attacker `Origin`:
- **`Access-Control-Allow-Origin` that equals the Origin you sent** (reflection), plus `Access-Control-Allow-Credentials: true` -> read anything credentialed.
- **`ACAO: null`** -> forge `null` from a sandboxed iframe.
- **`ACAO` reflects a crafted origin** that merely contains/ends-with/starts-with the real domain (weak allowlist).
- **CORS headers that appear only when you send `Origin`** (and vanish without it) -> the server generates ACAO from input (strong reflection signal).
- **`ACAO: *`** on an internal/intranet endpoint -> no-credential proxy read via a victim in that network.
- A server that **"wanted `*`" but reflects the origin** to work around the `*`+credentials ban.

Probe every secret-returning endpoint with a few Origin values and read back ACAO/ACAC:
```
curl -sI -H "Origin: https://evil.com"            https://target/api/user/profile
curl -sI -H "Origin: null"                        https://target/api/user/profile
curl -sI -H "Origin: https://target.com.evil.com" https://target/api/user/profile
curl -sI -H "Origin: https://eviltarget.com"      https://target/api/user/profile
curl -sI -H "Origin: https://sub.target.com"      https://target/api/user/profile
curl -sI -H "Origin: http://target.com"           https://target/api/user/profile
```
See `references/recognizing-and-surfaces.md`.

## 2. Where it hides

Credentialed JSON/REST/GraphQL APIs (`/api/user/profile`, `/api/account/billing`, `/api/requestApiKey`, `/wp-json/wp/v2/users`), SSO/OAuth token endpoints, "export my data" endpoints, anything returning an API key / CSRF token / session blob, apps that trust their own subdomains (CORS allowlist, redirect allowlist, postMessage trust), third-party-hosted subdomains, and internal/admin services reachable from an employee's browser. The highest-value target is any endpoint that returns a **long-lived secret the attacker can replay** (API key, auth token) -> direct account takeover (Kettle's API-key theft; Hostinger's token-theft ATO).

## 3. Test methodology

1. **Find a secret-returning, credentialed endpoint** and capture its normal response.
2. **Determine the ACAO decision**: send `Origin: https://evil.com`. Reflected + `ACAC: true` -> vulnerable immediately. Not reflected -> probe the allowlist shape (next step).
3. **Probe allowlist/validation flaws** (see `references/origin-validation-bypasses.md`): suffix (`eviltarget.com`), prefix (`target.com.evil.com`), subdomain (`sub.target.com` and `anything.target.com`), unescaped-dot (`targetXcom`), underscore (`target_.attacker.com`, Chrome/Firefox), Safari host-splitters (`target.com}.attacker.com`), `null`, dev platforms (github.io/codepen/jsfiddle), protocol downgrade (`http://`).
4. **Check the credentials gate**: is `ACAC: true`? If not, is the target an **intranet/internal** endpoint where network location is the auth (then `ACAO: *` still exploitable via the victim's browser)? If neither, it is likely not realistically exploitable (see false positives).
5. **For subdomain trust** (`*.target.com`): find an **XSS** on, or a **takeover** of, any trusted subdomain, and host the credentialed read there (see `references/null-and-subdomain-trust.md`).
6. **Build the credentialed-read PoC** and exfiltrate (see `references/exploitation-and-impact.md`): `fetch(target,{credentials:'include'})` (or XHR `withCredentials=true`) then send the response to your sink. For `null`, run it inside a sandboxed iframe. On PortSwigger, host on the exploit server and deliver to the victim.
7. **Prove impact**: show you read a secret, and where possible chain it - read the API key/token, then replay it to take over the account. Confirm before claiming (a credentialed response the attacker origin actually read).

## 4. Known bypass / evasion patterns (summary)

- **Reflection**: ACAO = request Origin (the big one).
- **null**: `<iframe sandbox="allow-scripts" srcdoc="<script>fetch(...,{credentials:'include'})...</script>">`.
- **Allowlist**: suffix `evil-target.com`; prefix/substring `target.com.evil.com`; unescaped-dot `targetXcom`/`target.computer`; `localhost`-substring; subdomain takeover of a trusted `*.target.com`.
- **Parser chars**: underscore `_` (Chrome/Firefox), Safari splitters `}` `{` `` ` `` and `%60` - when the backend string/regex-checks but the browser's origin boundary is the attacker suffix.
- **Protocol**: trusting `http://sub.target.com` -> MITM downgrade defeats HTTPS/HSTS.
- **Wildcard workaround**: `*`+creds is inert, but a server reflecting the origin to "support credentials with any origin" is the live bug.
- **Intranet**: `ACAO: *` (no creds) + victim in the network -> proxy internal reads; PNA headers; DNS rebinding.
- **XSSI/JSONP**: add `callback=` -> `application/javascript` response readable via `<script>`, sidestepping CORS.
- **Cache poisoning**: missing `Vary: Origin` -> cache an attacker-influenced (reflected-header) response -> client/server-side XSS.

Full detail and payloads in `references/origin-validation-bypasses.md` and `references/null-and-subdomain-trust.md`.

## 5. Common false positives

- **`ACAO: *` without `ACAC: true` on a public, non-authenticated endpoint** - you can already fetch it yourself; no impact unless it's an intranet/network-auth resource.
- **`ACAO: *` + `ACAC: true`** - browsers REJECT this combination, so credentials are never sent; not exploitable unless the server actually *reflects* an origin.
- **Reflection on a non-sensitive endpoint** - reading public marketing data cross-origin is informative at most.
- **Reflected origin but the response has no secret** (no token/key/PII, no per-user data) - demonstrate what you can actually read before reporting.
- **A trusted third-party origin you cannot control** - only a finding if you can host on it (e.g. a whitelisted dev platform) or it has an XSS.
- **ACAC absent and the endpoint needs auth** - you'd have to supply credentials yourself; no realistic victim exploit.
- Always build a **working credentialed PoC**; a header probe alone is not proof of impact.

## 6. Reporting

Lead with the **endpoint + the exact ACAO decision that is wrong** (reflects any origin / trusts null / suffix-matches / trusts a subdomain / downgrades protocol) and **that `ACAC: true`**, then the **working PoC** that reads a secret from a test account, then the **impact chain** (read API key/token -> replay -> account takeover; or PII theft; or internal read). Include the raw request/response showing the reflected ACAO+ACAC, the PoC HTML, and the concrete data read. Give the fix: a **strict exact-string allowlist** of trusted origins (never reflect, never regex, never `null`), `ACAC: true` only where needed, restrict methods, add `Vary: Origin`, and remember CORS is browser-side only - it is not a substitute for server-side auth. See `references/prevention-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (7 sources, 7 extracted notes) with links.
