# Extract: H1 #409370 - HackerOne CPDoS (cache-poisoned DoS)

- **Vuln type / sub-variant:** Cache-Poisoned Denial of Service (CPDoS) via unkeyed X-Forwarded-Port/Host reflected into a redirect.
- **Target type:** www.hackerone.com pages that issue redirects built from X-Forwarded-* headers, behind a cache.
- **Recon signal:** `X-Forwarded-Port`/`X-Forwarded-Host` value lands in the `Location` redirect; response is cacheable.
- **Root cause:** Unkeyed X-Forwarded-Port/Host reflected into the redirect target; cache stores the broken redirect.
- **Exploitation steps:** `curl -H 'X-Forwarded-Host: www.hackerone.com:123' https://www.hackerone.com/index.php?dontpoisoneveryone=1` -> redirect to a dud port gets cached -> every subsequent visitor is redirected to the dead port (page down) until expiry; re-poison indefinitely.
- **Bypasses used:** `dontpoisoneveryone=1` cache-buster to prove without harming real users.
- **Impact:** Persistent DoS of all redirects on the site (no XSS needed).
- **Bounty:** $2,500.
- **One-line lesson:** WCP impact is not only XSS - an unkeyed header reflected into a redirect/resource URL gives Cache-Poisoned DoS (dud port, broken redirect, oversized-header error page cached), taking the page down for everyone.
- **Source:** HackerOne #409370 (albinowax). https://hackerone.com/reports/409370
