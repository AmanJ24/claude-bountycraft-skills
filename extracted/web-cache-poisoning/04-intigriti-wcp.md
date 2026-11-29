# Extract: Intigriti - Exploiting web cache poisoning

- **Vuln type / sub-variant:** X-Forwarded-Host host-header-injection poisoning; underscore/dash internal-mapping cache-key BYPASS; regex-validation bypass.
- **Target type:** Apps that add custom routing/URL-gen headers (X-Forwarded-Host, X-Original-URL) behind a cache.
- **Recon signal:** `X-Forwarded-Host` with a malicious value changes the response (e.g. 500, or reflected into canonical/script URLs); the real Host is keyed, XFH is not.
- **Root cause:** XFH reflected unsanitized into dynamically generated URLs; environments collapse `X-Forwarded-Host` and `X_Forwarded_Host` to the same internal variable (`HTTP_X_FORWARDED_HOST`), a many-to-one mapping.
- **Exploitation steps:** inject `X-Forwarded-Host: attacker.com` -> script/canonical URLs resolve to attacker; if XFH is keyed, inject the UNDERSCORE form `X_Forwarded_Host` so the cache sees a different (unkeyed) header while the backend still honors it.
- **Bypasses used:** underscore header variant for cache-key bypass; regex bypass `www.example.com.attacker.com` / `non-existent.example.com`.
- **Impact:** Cached resource-import hijack / redirect / XSS served to all.
- **Bounty:** n/a (guide).
- **One-line lesson:** When the cache keys the dashed `X-Forwarded-Host`, try the underscore `X_Forwarded_Host` - the backend collapses both to one variable, so you bypass the key while keeping the value.
- **Source:** Intigriti - Exploiting web cache poisoning vulnerabilities. https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-web-cache-poisoning-vulnerabilities
