# Extract: PortSwigger CSRF topic (spine)

- **Vuln type / sub-variant:** CSRF (all variants); the canonical 3-condition model + the 12-lab bypass ladder.
- **Target type:** Any state-changing endpoint authenticated solely by an auto-sent cookie (change email/password, transfer funds, permission changes).
- **Recon signal:** A sensitive POST/GET whose only auth is `Cookie: session=...`, with no unpredictable parameter; SameSite not blocking.
- **Root cause:** App relies ONLY on the session cookie (which the browser auto-adds cross-site) to authorize an action; same-origin policy does not stop cross-site REQUESTS, only reading responses.
- **Exploitation steps:** 1) find a state-changing action; 2) confirm cookie-only auth + no unpredictable param; 3) build an auto-submitting form (Burp Generate CSRF PoC) or a single GET URL (`<img src>`); 4) deliver via attacker page/link; 5) victim's browser sends it with their cookie.
- **Bypasses used:** the ladder - token: method-dependent, present-dependent, not-session-bound, tied-to-non-session-cookie, duplicated-in-cookie; SameSite: Lax method-override, Strict client-redirect, Strict sibling-domain, Lax cookie-refresh; Referer: present-only, broken-substring.
- **Impact:** Change email -> password reset -> full ATO; admin actions -> full app compromise.
- **Bounty:** n/a (reference).
- **One-line lesson:** CSRF = a state-changing request authenticated purely by an auto-sent credential with no attacker-unguessable value; every defense (token/SameSite/Referer) is a layer you test and bypass.
- **Source:** PortSwigger Web Security Academy - CSRF. https://portswigger.net/web-security/csrf
