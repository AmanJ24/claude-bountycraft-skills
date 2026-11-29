# Extract: H1 #834366 - HackerOne login CSRF

- **Vuln type / sub-variant:** Login CSRF + anti-CSRF token type-confusion (array) bypass.
- **Target type:** Login (session create) endpoint on hackerone.com (Rails/Devise).
- **Recon signal:** Login POST proceeds without a valid session-bound authenticity token; token supplied as an array is accepted.
- **Root cause:** Devise parameter-authentication path let the login POST bypass the authenticity-token check; `authenticity_token[]` (array) defeated a naive string comparison.
- **Exploitation steps:** craft a cross-site login POST forcing the victim's browser to log into the ATTACKER's account; send `authenticity_token[]=...` to bypass the token compare.
- **Bypasses used:** token-as-array type confusion; framework param-auth re-enabling login CSRF.
- **Impact:** Victim silently logged into attacker-controlled account (low alone; setup half of login-CSRF+XSS or activity-capture chains).
- **Bounty:** $500 (Low 3.8).
- **One-line lesson:** Login forms need CSRF protection too (pre-session token); test anti-CSRF tokens for ARRAY/type confusion (`token[]=x`), not only absent/blank/random.
- **Source:** HackerOne #834366 (what_web; analysis Jobert Abma). https://hackerone.com/reports/834366
