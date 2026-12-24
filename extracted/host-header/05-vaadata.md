# Note: Host Header Attacks - exploitations and security tips (Vaadata)

- **Vuln type / sub-variant**: Practitioner overview - Host injection into reflected sinks, redirects, password reset, cache poisoning, and SSRF-adjacent routing.
- **Target type**: Apps reflecting the Host into HTML/redirects/emails; apps behind caches/proxies.
- **Recon signal**: Host reflected in response body/headers (e.g. a Location redirect or a `<link>`/`<script src>`); X-Forwarded-Host honored; reset emails.
- **Root cause**: Unvalidated Host used to build URLs or trusted for routing/security.
- **Exploitation**: Inject an attacker domain via Host or X-Forwarded-Host -> poisoned redirect / reset link / cached resource; probe classic injections (XSS reflected via Host is usually only exploitable through a cache).
- **Bypasses**: Override headers; ambiguous Host; port tricks.
- **Impact**: ATO (reset poisoning), open redirect, cache poisoning, info leak.
- **Mitigations (their emphasis)**: use a server-side configured canonical domain; validate Host against an allowlist (framework support, e.g. Django ALLOWED_HOSTS); disable X-Forwarded-Host unless needed; prefer relative URLs.
- **Lesson**: The same reflected/trusted-Host pattern recurs across sinks; validate centrally.
- **Source**: Vaadata, Host Header Attacks, Exploitations and Security Tips, https://www.vaadata.com/en/blog/host-header-attacks-exploitations-and-security-tips/, read 2026-12-24.
