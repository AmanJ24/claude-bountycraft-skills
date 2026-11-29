# Extract: H1 #3081691 - Hostinger 1-click ATO via trusted-subdomain token theft

- **Vuln type / sub-variant:** Trusted-subdomain weak-link (CORS/redirect trust) -> XSS on subdomain -> auth-token theft -> ATO.
- **Target type:** `auth.hostinger.com` (token-bearing) trusting `marketing.hostinger.com` (third-party-hosted subdomain) in its redirect allowlist.
- **Recon signal:** Main app trusts a subdomain for redirects/CORS/postMessage; that subdomain is third-party-hosted and/or has reflected HTML/JS injection.
- **Root cause:** Trusting a subdomain that is only as secure as its (weak, third-party) hosting; token reachable from that context.
- **Exploitation steps:** craft `auth.../login?redirectUrl=<marketing-subdomain-xss-with-script-exfil>`; victim (logged in or logging in via the link) is redirected to the whitelisted subdomain; injected script exfiltrates the auth token (window.location) to attacker; attacker mints a JWT (`POST /hpanel/auth/auth-token`) -> full ATO.
- **Bypasses used:** trusted-subdomain redirect allowlist; reflected XSS on the subdomain.
- **Impact:** Full account takeover (hPanel, website builder, VPS, email, PII). Severity High 7.5.
- **Bounty:** hidden (High). Downgraded for "victim must be logged in" complexity.
- **One-line lesson:** Enumerate the main app's trusted subdomains (CORS/redirect/postMessage allowlists); one XSS or takeover there steals the main app's tokens cross-origin -> ATO. This is the "Exploiting XSS via CORS trust" pattern in the wild.
- **Source:** HackerOne #3081691 (aziz0x48 / Hostinger). https://hackerone.com/reports/3081691
