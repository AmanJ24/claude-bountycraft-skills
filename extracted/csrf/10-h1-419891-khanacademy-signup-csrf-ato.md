# Extract: H1 #419891 - Khan Academy signup-email CSRF -> ATO

- **Vuln type / sub-variant:** CSRF on a JSON/REST API endpoint via credentialed XHR (form-urlencoded, no preflight).
- **Target type:** `POST /signup/email` API that reassociates an account's (unconfirmed) email.
- **Recon signal:** API endpoint changes account email with no anti-CSRF token and no header check; accepts `application/x-www-form-urlencoded`.
- **Root cause:** State-changing API endpoint did not verify intent (no token, no custom-header / Origin check).
- **Exploitation steps:** on page load, `XMLHttpRequest` POST to `/signup/email` with `withCredentials=true` and `Content-Type: application/x-www-form-urlencoded`, body `email=attacker@...`; logged-in victim with an unconfirmed email gets their email reassociated; attacker then password-resets -> ATO.
- **Bypasses used:** form-urlencoded content type keeps it a CORS simple request (no preflight) so cross-origin credentialed send works; `withCredentials=true` rides the session cookie.
- **Impact:** Account takeover for accounts with unconfirmed emails (rated High 7~8.9).
- **Bounty:** Hidden.
- **One-line lesson:** An "API" is not CSRF-safe: a credentialed form-urlencoded XHR forges it cross-origin; precondition-narrowed CSRF (unconfirmed-email only) still rates High when the outcome is ATO.
- **Source:** HackerOne #419891 (rlaneth / Khan Academy). https://hackerone.com/reports/419891
