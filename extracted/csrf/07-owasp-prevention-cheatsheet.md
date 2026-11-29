# Extract: OWASP CSRF Prevention Cheat Sheet

- **Vuln type / sub-variant:** Prevention reference (the inverse map: each missing/mis-implemented defense is the finding).
- **Target type:** All state-changing endpoints; JSON APIs; login forms; client-side request builders.
- **Recon signal (as a finding):** token not session-bound; present-only token check; naive (unsigned) double-submit; SameSite-only; Origin check that substring-matches; login form with no pre-session token; JSON API that also accepts text/plain; JS that builds a request target from attacker-influenced input.
- **Root cause:** Weak implementation of an otherwise-correct defense.
- **Exploitation steps:** n/a (defensive); used to name the exact weakness in a report.
- **Bypasses used:** naive double-submit defeated by cookie injection (CRLF/subdomain); substring Origin check defeated by domain-in-path; SameSite defeated by same-site/2-min.
- **Prevention patterns:** Synchronizer Token Pattern (per-session, body/custom-header, never URL); Signed Double-Submit (HMAC, session-bound) RECOMMENDED; Fetch Metadata (`Sec-Fetch-Site` reject cross-site); disallow simple content types / require a custom header; verify Origin/Referer + `__Host-` cookie prefixes; SameSite (defense-in-depth only); user-interaction (re-auth/CAPTCHA); login-CSRF -> pre-session token + session rotation on login; client-side CSRF -> validate the input driving the request.
- **Impact:** n/a.
- **Bounty:** n/a.
- **One-line lesson:** Every OWASP defense, when missing or mis-built, is a named CSRF finding; "signed double-submit / session-bound token / Origin check / custom header" are the fixes to recommend.
- **Source:** OWASP - CSRF Prevention Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
