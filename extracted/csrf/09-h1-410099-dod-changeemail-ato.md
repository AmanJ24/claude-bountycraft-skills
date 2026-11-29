# Extract: H1 #410099 - DoD change-email CSRF -> ATO

- **Vuln type / sub-variant:** Classic POST CSRF (no token) on profile update -> account takeover chain.
- **Target type:** "Account details" / profile-update endpoint of a DoD ShopCart web app.
- **Recon signal:** POST that updates account data (incl. email) with no anti-CSRF token or CAPTCHA.
- **Root cause:** No anti-CSRF protection on a state-changing account-detail endpoint.
- **Exploitation steps:** 1) host CSRF form that sets the victim's email to the attacker's; 2) logged-in victim opens it -> email silently changed; 3) attacker does "Forgot password" with that email -> reset link -> resets password -> full ATO.
- **Bypasses used:** none needed (no defense present).
- **Impact:** Full account takeover (Medium severity rating, but ATO outcome).
- **Bounty:** Hidden (DoD VDP).
- **One-line lesson:** The archetypal CSRF->ATO: an unprotected change-email endpoint is enough, because email change pivots straight into the password-reset flow - "change email" is the highest-value CSRF target.
- **Source:** HackerOne #410099 (mik317 / U.S. Dept of Defense). https://hackerone.com/reports/410099
