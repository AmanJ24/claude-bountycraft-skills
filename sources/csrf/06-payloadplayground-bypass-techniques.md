# PayloadPlayground - CSRF Bypass Techniques: Defeating SameSite, Token Validation, Referer
Source: https://payloadplayground.com/blog/csrf-bypass-techniques-modern-web
Published 2025-04-05
Scraped: 2026-11-29

## Classic flow
Victim authed to bank.com -> visits evil.com -> evil silently submits form to bank.com/transfer ->
browser auto-adds session cookie -> bank processes as legitimate.
Basic auto-submit PoC: `<body onload="document.getElementById('csrf').submit()">` + hidden form.

## Token-validation bypasses
- **Remove the token entirely** - the most common bug: app validates the token only IF PRESENT.
  Drop the `csrf_token` param from the request.
- **Use a different user's token** - if validation checks existence but not OWNERSHIP (not
  session-bound), hardcode the attacker's own valid token.
- **Token in URL param** - may leak via Referer to third-party analytics/CDN logs.
- **Weak/predictable token** - time-based, sequential, or derived from session id -> forgeable.

## SameSite bypasses
- **Lax + state-changing GET**: `<img src="https://target.com/api/delete-account?confirm=1">` or
  `<meta http-equiv="refresh" content="0; url=.../api/action?param=evil">` (top-level navigation).
- **Lax + method override**: `GET /api/transfer?_method=POST&amount=1000&to=attacker`.
- **SameSite=None without Secure**: modern browsers reject the cookie; legacy may process.
- **Chrome 2-minute Lax exception**: cookies with no explicit SameSite default to Lax but are sent on
  cross-site POST for ~2 min after being set (OAuth compat). Fire CSRF within 2 min of a new session.

## Referer bypasses
- **Suppress Referer**: `<meta name="referrer" content="no-referrer">` (defeats present-only checks).
- **Target domain appears in Referer**: if the check is a substring match, host the PoC at
  `https://target.com.evil.com/poc.html` or `https://evil.com/target.com/poc.html`.

## JSON CSRF
- **Content-Type spoof with text/plain**: smuggle JSON across input name/value if the server accepts
  text/plain or ignores trailing junk:
  `<form enctype="text/plain"><input name='{"amount":1000,"to":"attacker","ignore":"' value='"}'>`
- **CORS-based JSON CSRF**: if the API has a CORS misconfig allowing credentialed arbitrary origins,
  a plain `fetch(url,{method:'POST',credentials:'include',headers:{'Content-Type':'application/json'},
  body:JSON.stringify({...})})` works. (This is really a CORS bug enabling CSRF - cross-ref cors skill.)

## Multi-step CSRF
Multi-step sensitive actions ("Are you sure?") are still vulnerable if each step uses missing/
predictable tokens: auto-submit step 1, then after a timeout append and submit a step-2 confirm form.

## Clickjacking-assisted CSRF
If a token IS present but the page is framable, overlay the real form and trick the user into
clicking submit (the real token rides along).

## Testing methodology
1. Identify state-changing requests (settings, transfers, admin).
2. Token tests: remove / substitute own / check scope (session-bound?).
3. Inspect Set-Cookie SameSite values.
4. Try GET-based state change even if POST expected.
5. Referer: suppression + domain-in-path/subdomain tricks.
6. JSON endpoints: text/plain encoding + CORS misconfig.

## Rough effectiveness (author's table, directional not authoritative)
XSS-assisted 89%, CORS pivot 62%, JSON-no-token 55%, Lax-GET 48%, Referer-spoof 35%, token-leak-via-
Referer 28%, Flash (legacy) 15%.
```
