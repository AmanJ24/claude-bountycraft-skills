# Extract: PortSwigger Academy - CORS topic + 3 labs

- **Vuln type / sub-variant:** Basic origin reflection [lab], weak-allowlist parse errors, trusted null [lab], XSS-via-CORS-trust, trusted-insecure-protocol/TLS-break [lab], intranet (no creds).
- **Target type:** `/sensitive-victim-data`, `/api/requestApiKey` style endpoints with `ACAC: true`.
- **Recon signal:** Reflected Origin in ACAO; `ACAO: null`; allowlist that trusts a subdomain or `http://` subdomain; `ACAO: *` on an internal app.
- **Root cause:** Dynamic ACAO generation / lenient allowlist / trusting subdomains / not restricting protocol.
- **Exploitation steps:** reflection -> `XHR withCredentials` the secret, exfil via `location=//attacker/log?key=...`; null -> sandboxed iframe `data:text/html` runs the same XHR; XSS-trust -> inject `subdomain/?xss=<script>cors-stuff</script>`; insecure-protocol -> MITM redirects victim to the http subdomain, spoofs a page that fires the CORS read (defeats HTTPS/HSTS/secure-cookies).
- **Bypasses used:** null via sandboxed iframe; suffix `hackersnormal-website.com`; prefix `normal-website.com.evil-user.net`.
- **Impact:** Read API key / CSRF token / PII cross-origin -> ATO; intranet proxy read.
- **Bounty:** n/a (labs).
- **One-line lesson:** Three driveable patterns (reflect-origin, trusted-null, trusted-insecure-protocol) + the insight that even a "correct" CORS trust is only as safe as the trusted origin's XSS posture.
- **Source:** PortSwigger Web Security Academy - CORS. https://portswigger.net/web-security/cors
