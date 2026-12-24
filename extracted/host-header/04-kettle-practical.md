# Note: Practical HTTP Host Header Attacks (James Kettle, 2013 foundational)

- **Vuln type / sub-variant**: The original taxonomy - password reset poisoning, cache poisoning, and Host-based routing abuse.
- **Target type**: Web apps (notably frameworks like old Django/Rails/Drupal/Joomla) that read the Host for absolute URLs; caches; load balancers.
- **Recon signal**: App emits links/redirects/script-src built from the Host; `X-Forwarded-Host` respected; password-reset emails with a Host-derived domain.
- **Root cause**: Frameworks and off-the-shelf apps default to `_SERVER['HTTP_HOST']` / `X-Forwarded-Host` for self-referential URLs.
- **Exploitation (as first documented)**:
  - Password reset poisoning: set Host/X-Forwarded-Host to the attacker's domain so the reset link points there; harvest the token.
  - Cache poisoning: poison a cached page with an attacker Host so an injected absolute resource (e.g. a script import) is served to all users -> stored XSS / redirect.
  - Spoofed routing / password-reset against real CMSes (the post demonstrates against popular platforms).
- **Bypasses**: `X-Forwarded-Host` to override a validated Host; absolute-URI request line; dup Host headers.
- **Impact**: Account takeover, persistent cache poisoning, mass user compromise.
- **Lesson** (Kettle): create an allowlist of trusted domains and validate Host against it; this was the writeup that put Host header attacks on the map (cited as the origin by PortSwigger).
- **Source**: James Kettle, Practical HTTP Host Header Attacks, Skeleton Scribe (2013), https://www.skeletonscribe.net/2013/05/practical-http-host-header-attacks.html, read 2026-12-24.
