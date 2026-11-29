# OWASP - Cross-Site Request Forgery Prevention Cheat Sheet (distilled)
Source: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
Scraped: 2026-11-29 (full page saved; prevention structure distilled here, our own words)

## Definition / why it works
A malicious site/email/message tricks an authenticated user's browser into an unwanted action on a
trusted site. Works because browsers auto-include all cookies (incl. session) and unprotected sites
can't tell a forged authenticated request from a real one. Impact is bounded by the user's own
privileges (transfer funds, change password, elevate privileges, etc.).

## Primary defense: token-based mitigation
- **Synchronizer Token Pattern (STP)** - server generates a per-session (or per-request) unique,
  unpredictable token; embed in each form (hidden field) / send as a custom header; server verifies
  it matches the session-stored value. Must be tied to the user session. Transmit in the body or a
  custom header, NOT in the URL (leaks via Referer/logs/history).
- **Signed Double-Submit Cookie (RECOMMENDED when stateless)** - token is HMAC-signed and bound to
  the session; set as a cookie AND sent in the request; server verifies signature + match.
- **Naive Double-Submit (DISCOURAGED)** - just compare a cookie value to a request value, no
  signing/binding. Bypassable via cookie injection (CRLF / subdomain sets the cookie) and
  MITM-cookie-write.

## Defense via headers
- **Fetch Metadata** (`Sec-Fetch-Site`) - reject state-changing requests where `Sec-Fetch-Site` is
  `cross-site` (and often `same-site` for strict). Modern, easy, but check browser coverage + add a
  fallback.
- **Disallow simple requests / require a custom header** - require a non-simple Content-Type
  (reject `text/plain`, `application/x-www-form-urlencoded`, `multipart/form-data` for sensitive
  JSON APIs so a form can't send them) AND/OR require a custom header (e.g. `X-Requested-With`) that
  a cross-site form cannot set without a CORS preflight the server never approves.
- **Verify Origin/Referer** - compare the source Origin (preferred) / Referer against the target
  origin; use `__Host-` cookie prefixes to pin cookies to the exact host/path so a subdomain can't
  shadow them.

## Defense in depth
- **SameSite cookie attribute** - Lax/Strict reduce cross-site cookie sending. LIMITATIONS: only
  blocks cross-SITE (not same-site/sibling-subdomain); default-Lax has the 2-min cross-site-POST
  window; not a substitute for tokens.
- **User-interaction-based** - re-authentication, one-time token, or CAPTCHA for the most sensitive
  actions.

## Client-side CSRF (important)
JS that builds a request from attacker-influenced input (URL fragment, postMessage, DOM) can forge
a same-origin state-changing request carrying the real CSRF token - the token is included by the
app's own JS. Mitigate by validating the input that drives the request target/parameters, not just
by having a token. (Cross-ref: Doyensec CSPT2CSRF.)

## Login CSRF
Forcing a victim to log into the ATTACKER's account. Defend the login form with a pre-session CSRF
token too (not only post-login forms), and reset/rotate the session on login.

## Takeaways for the hunter
Every item above is a defense that, when MISSING or MISIMPLEMENTED, is the finding: token not
session-bound, token present-only check, double-submit not signed, SameSite-only, Origin check that
substring-matches, login form with no pre-session token, JSON API that also accepts text/plain.
```
