# Extract: YesWeHack - ultimate CSRF guide

- **Vuln type / sub-variant:** POST-based, GET-based, stored CSRF, login CSRF (+XSS chain), method-override.
- **Target type:** Account settings (email/password/role), delete-account, fund transfer; user-generated-content areas (stored CSRF via `<img>`).
- **Recon signal:** State change over POST with an empty/absent/global token; a state-changing GET (`/delete?id=3`); an action whose token is shared across users (not session-tied).
- **Root cause:** Missing or mis-validated anti-CSRF; using GET for state changes; token not bound to the user session.
- **Exploitation steps:** POST - auto-submit hidden form (`document.forms[0].submit()`, `history.pushState` to hide URL); GET - `<img src=endpoint?param=evil>`; stored - plant `<img>` in a comment/post so every viewer fires it; login CSRF - force victim into attacker's account, then authenticated stored XSS runs.
- **Bypasses used:** empty-token accepted; token-not-session-bound (reuse one token for all users); Referer suppressed with `<meta name="referrer" content="never">`; method-override `_method=DELETE` on a POST form.
- **Impact:** ATO (email/password change), privilege escalation (guest->admin), account deletion, data theft via login-CSRF+XSS.
- **Bounty:** n/a (guide); notes high/critical when chained.
- **One-line lesson:** The value of a CSRF is the state-changing method you reach; GET-for-actions and non-session-bound tokens are the two most common footguns, and login CSRF is the setup half of a chain.
- **Source:** YesWeHack - The ultimate Bug Bounty guide to exploiting CSRF. https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-csrf-vulnerabilities
