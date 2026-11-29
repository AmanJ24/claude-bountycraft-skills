# Prevention and reporting

## The impact ladder (lead your report with the highest you can prove)
1. **Account takeover** - change-email (or add-email) via CSRF, then password reset on the attacker
   email (DoD #410099, Khan Academy #419891). The canonical high-impact chain.
2. **Privilege escalation** - CSRF a role/permission change (guest -> admin) or add-admin.
3. **Financial / irreversible** - transfer funds/points, place/cancel orders, delete account/data.
4. **Security-control removal** - disable 2FA, remove a recovery method, add an attacker recovery
   email / API key / webhook (persistence).
5. **Login CSRF** - force the victim into the attacker's account; low alone, but the setup half of a
   chain (login CSRF + authenticated stored XSS; or capturing what the victim then enters).
6. **GraphQL mutation CSRF** - note it is system-wide (all mutations), raising severity.

## What a strong report contains
- The **raw vulnerable request** (headers + body), highlighting that auth is cookie-only and showing
  the token/defense state.
- The **exact defense that failed**, named precisely: no token / token-present-only / token-not-
  session-bound / token-array-confusion / naive-double-submit / method-skipped-token (GET/HEAD) /
  content-type-parsed (urlencoded/text-plain) / SameSite-Lax-GET / SameSite-2min-window / SameSite-
  Strict-client-redirect / sibling-subdomain / Referer-suppressed-or-substring.
- The **working PoC** (self-contained HTML, or the exploit-server delivery).
- The **precondition** (logged-in victim; any narrowing such as "email must be unconfirmed") and the
  **demonstrated outcome** on a test account (show the state actually changed).
- The **fix** (below).

## Confirm before you claim
CSRF is blind - you send but cannot read the response cross-origin. Verify the state change by
inspecting the victim/test account afterward. A 200 that re-renders the form is NOT a solve. For
"token bypass" findings, prove the server accepted the request WITHOUT a valid session-bound token.

## Fixes to recommend (OWASP)
- **Synchronizer Token Pattern** - per-session (or per-request) unpredictable, **session-bound**
  token; transmit in the body or a **custom header**, never in the URL; validate on **every**
  state-changing request regardless of method/content-type.
- **Signed double-submit** (if stateless) - HMAC-signed, session-bound; naive double-submit is
  discouraged (cookie-injection defeats it).
- **Fetch Metadata** - reject state-changing requests where `Sec-Fetch-Site: cross-site` (with a
  fallback for older browsers).
- **Require a custom header** on sensitive APIs (a cross-site form can't set one without a preflight
  the server refuses) AND reject the simple content types (`text/plain`, urlencoded, multipart) for
  JSON endpoints.
- **Verify Origin/Referer** against an allowlist (exact origin, not substring); use `__Host-` cookie
  prefixes so a subdomain can't shadow the cookie.
- **SameSite** = defense-in-depth only (Lax/Strict), never the sole control; remember the 2-minute
  default-Lax window and the same-site/sibling gap.
- **Re-authentication / step-up** (password or 2FA) for the most sensitive actions (email/password
  change, payouts).
- **Login CSRF** - issue a **pre-session token** on the login form and **rotate the session** on
  successful login.
- **GraphQL** - only accept mutations over POST with `application/json`; enforce anti-CSRF tokens;
  never leave GraphiQL exposed; don't implement state changes as queries.

## Cross-skill note
If the real win is reading the response/token cross-origin -> that's a **CORS** finding. If a token
is present but defeated via same-origin JS -> that's **XSS**. If the action shouldn't be allowed for
this caller at all -> **access-control**. OAuth `state`/redirect_uri CSRF -> **access-control**.
