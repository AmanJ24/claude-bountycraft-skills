# Prevention and reporting

## What a strong report contains
- The **endpoint** and that it returns a secret (API key / token / PII / per-user data), in-session.
- The **raw request/response** showing the attacker-controlled `Origin` reflected into
  `Access-Control-Allow-Origin` AND `Access-Control-Allow-Credentials: true`.
- The **precise ACAO decision that is wrong**, named: reflects-any-origin / trusts-`null` /
  suffix-match / prefix-match / substring / unescaped-dot-regex / parser-char (underscore/Safari) /
  trusts-`*.subdomain` / trusts-`http://`-subdomain / reflect-workaround-of-wildcard+creds.
- A **working credentialed PoC** that reads the secret from a test account, and the exfiltrated value.
- The **impact chain** (ideally read -> replay -> account takeover), demonstrated, not asserted.
- The **fix** (below).

## Confirm before you claim
A CORS finding requires: your origin reflected in ACAO + `ACAC: true` + a credentialed `fetch` that
returns the secret. Header reflection alone, `ACAO: *` without `ACAC`, or an endpoint with no secret
are not demonstrated impact. For `null`, prove it via the sandboxed-iframe PoC, not just a `curl`.

## Severity guidance
- Replayable secret (API key / auth token) -> **ATO**, Critical/High.
- Session/CSRF token or sensitive PII -> High.
- Low-sensitivity per-user data or enumeration (e.g. `wp-json` usernames) -> Medium.
- `ACAO: *` without credentials on public data -> usually Informational, UNLESS it's an intranet
  resource reachable via the victim's browser (then raise it - internal read).

## Fixes to recommend
- **Exact-string allowlist** of trusted origins. Never reflect the request Origin; never validate with
  regex / prefix / suffix / substring; compare the full origin string against a fixed set.
- **Never whitelist `null`** - it's forgeable from any sandboxed iframe.
- **Don't trust all subdomains** unless you own and monitor every one (and watch for takeovers); scope
  trust to specific, controlled origins.
- **Restrict the protocol** to `https://`; never trust `http://` origins.
- **`Access-Control-Allow-Credentials: true` only where genuinely needed**; prefer unauthenticated,
  non-sensitive responses for broad CORS.
- **Restrict `Access-Control-Allow-Methods`/`-Headers`** to what the endpoint needs.
- **Set `Vary: Origin`** whenever ACAO is generated dynamically (prevents cache poisoning of the ACAO).
- **Private Network Access**: internal services should require auth + TLS, validate Host, and opt into
  PNA; do not rely on network location as authentication.
- **CORS is browser-side only** - it is NOT a server-side access control. Keep authentication, session
  management, and authorization on sensitive endpoints regardless of CORS (an attacker can forge a
  request from any trusted origin directly).

## Cross-skill note
If the goal is a state change without reading the reply -> that's **CSRF** (and CORS is not a CSRF
defense; a reflect+credentials misconfig additionally lets CSRF read the response). The XSS you pivot
through on a trusted subdomain is **xss**. Replaying the stolen token / the endpoint's own authz is
**access-control**. The intranet pivot / DNS rebinding overlaps **ssrf**.
