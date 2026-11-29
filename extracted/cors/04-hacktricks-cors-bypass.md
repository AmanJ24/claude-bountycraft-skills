# Extract: HackTricks - CORS Misconfigurations & Bypass (catalogue)

- **Vuln type / sub-variant:** Full bypass catalogue: reflection, null (srcdoc + data:), regex char bypasses (underscore Chrome/Firefox, Safari `}`/`{`/backtick splitters), PNA/private-network, DNS rebinding, XSSI/JSONP callback, Vary:Origin cache poisoning.
- **Target type:** Credentialed APIs; internal/localhost services; JSONP endpoints.
- **Recon signal:** ACAO reflection; `ACAO: null`; regex allowlist; a `callback=` param that flips response to `application/javascript`; `Access-Control-Request-Private-Network` preflight.
- **Root cause:** Host regex ignores parser discrepancies; `null` trusted; JSONP returns cookie-auth'd data readable via `<script>`; private-network enforcement incomplete.
- **Exploitation steps:** reflection XHR; null via sandboxed iframe (`data:` or `srcdoc`); for intranet use PNA (`Access-Control-Allow-Private-Network: true`) or DNS rebinding (first-then-second / multi-A / cache flood, rebind to `127.0.0.1`/`0.0.0.0`/CNAME-internal); JSONP add `callback=`.
- **Bypasses used:** `target.application_.arbitrary.com` (underscore), `target.application}.arbitrary.com` (Safari), `example.com.{.attacker.com`; `0.0.0.0` reaches localhost (Linux/Mac); CNAME to internal zones (Firefox DoH fallback); `\r` in Origin -> IE/Edge header-injection -> UTF-7 stored XSS via cache.
- **Impact:** Credentialed read, internal-service read, stored/client XSS via cache, SOP break via rebinding.
- **Bounty:** n/a (reference).
- **One-line lesson:** When a regex/parser guards the Origin, fuzz browser-specific host characters (`_`, Safari splitters); for internal targets, PNA + DNS rebinding turn the victim's browser into a proxy.
- **Source:** HackTricks - CORS Misconfigurations & Bypass. https://hacktricks.wiki/en/pentesting-web/cors-bypass.html
