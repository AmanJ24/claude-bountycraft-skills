# Anti-CSRF token validation bypasses

Work this list top-to-bottom against any token-protected state-changing request. After each attempt,
confirm the action ACTUALLY happened (a 200 that re-renders the form is not success).

## 1. Remove the token entirely
Drop the `csrf_token`/`authenticity_token`/`_token`/`__RequestVerificationToken` parameter. Many apps
validate the token only **if present** (PortSwigger "token validation depends on token being
present"). Also try removing the token HEADER if it's sent as a header.
```
POST /change-email        (no csrf_token param)
email=attacker@evil.com
```

## 2. Send it blank
`csrf_token=` with an empty value. Empty-accepted is common (YesWeHack CMS role-change example).

## 3. Send a different valid token (test session-binding) - the big one
Use the token from YOUR OWN account/session and hardcode it in the PoC. If the server checks the
token exists/is-well-formed but not that it belongs to the VICTIM's session, it accepts yours for
everyone (PortSwigger "token is not tied to user session"). Intigriti's key tip.
```
POST /change-email
csrf_token=<attacker_account_valid_token>&email=attacker@evil.com
```

## 4. Send a random / same-length value
Some checks only verify length or format. Try a random string, then a random string of the SAME
length as a real token.

## 5. Array / type confusion
Send the token as an array: `csrf_token[]=x` or JSON `"csrf_token":["x"]`. A naive string comparison
(`params[:token] == session[:token]`) can pass when an array is supplied (HackerOne login CSRF
#834366 - `authenticity_token[]` bypass).

## 6. Predictable / weak token
Check whether the token is sequential, timestamp-based, a hash of the username/email, or derived
from the session id. If you can compute it, forge it. Decode (base64/hex/JWT) and look for structure.

## 7. Leaked token
- **In a response body** the attacker can read (an API that returns the token, or a GET that reflects
  it) - read then forge. If reading needs cross-origin, that's a CORS finding (cross-ref cors).
- **In a URL** -> leaks to third parties via the `Referer` header / logs / browser history; harvest
  and reuse.

## 8. Token tied to a non-session cookie (double-submit flaws)
- **Duplicated in a cookie** ("double submit"): the server only checks the body token equals the
  cookie token, not that either is session-bound. If you can SET that cookie (via a sibling-subdomain
  Set-Cookie, a cookie-injection/CRLF, or a separate endpoint that reflects a value into a cookie),
  set both halves to the same attacker value (PortSwigger "token duplicated in cookie", "token tied
  to non-session cookie"). Naive double-submit is OWASP-DISCOURAGED precisely for this.
- **Tied to a non-session cookie** the attacker controls: same idea - pin the cookie, match the body.

## 9. Method / content-type that skips the check
If none of the above works on POST, the token check may be scoped to POST+JSON only - jump to
`samesite-and-method-bypasses.md` (GET/HEAD verb confusion, `_method`) and
`content-type-json-and-graphql-csrf.md` (urlencoded / text-plain).

## Confirming vs false positive
A real bypass = the server performed the state change WITHOUT a valid session-bound token. Re-fetch
the victim account state to confirm. If the "bypass" response just returns the form/error, the token
IS enforced - don't report it.
