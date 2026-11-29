# Beyond XSS (aszx87410) - Same-site cookie, the savior of CSRF?
Source: https://aszx87410.github.io/beyond-xss/en/ch4/same-site-cookie/
Author: Huli (aszx87410)
Scraped: 2026-11-29

## SameSite values
- **None** - most lenient, "no SameSite" (cookie sent cross-site). Requires Secure flag; without it
  modern browsers reject the cookie.
- **Lax** - cookie sent only on "top-level navigation" that is a safe method: `<a href>` or
  `<form method="GET">`. NOT sent on cross-site POST, iframes, `<img>`, fetch.
- **Strict** - cookie sent ONLY on same-site requests. Even clicking a cross-site `<a href>` to the
  target does NOT include it (bad UX: following a link to Google shows logged-out).

Since Feb 2020 (Chrome) / Aug 2020 (Firefox), cookies with NO SameSite attribute default to Lax.

## Two-set-cookie pattern (Amazon style)
Set 1 = no SameSite, keeps login status from anywhere; Set 2 = SameSite-protected, required for
sensitive ops. Even with Set 1 stolen, attacker can't perform actions.

## Bypass 1: state-changing GET (Lax doesn't stop GET)
Lax allows `location = 'https://api.example.com/delete?id=3'` (top-level GET navigation). So any
"action via GET" (`/delete?id=3`) is CSRF-able even under default Lax.

## Bypass 2: method override (defeats Lax)
HTML forms only do GET/POST. Frameworks let `X-HTTP-Method-Override` header or `_method` query param
set the real method. So `GET /api/deleteMyAccount?_method=POST` is a top-level GET navigation (Lax
sends the cookie) that the server treats as POST. Ref: hazanasec "Bypassing Samesite Cookie
Restrictions with Method Override" lists frameworks with this on by default.

## Bypass 3: the 2-minute Lax window (default-Lax only, NOT explicit Lax)
Firefox/Chrome permit cookies WITHOUT an explicit SameSite attribute to be sent on top-level
CROSS-SITE POST requests for the first ~2 minutes after being set (to not break login flows). So if
the victim just logged in (cookie freshly written), an auto-submit `<form method=POST>` CSRF
succeeds. Does NOT apply if the site explicitly sets `SameSite=Lax`.

## Bypass 4: same-site is not same-origin (sibling-domain CSRF)
SameSite only blocks CROSS-SITE. `sandbox.facebook.com` and `www.facebook.com` are SAME-SITE, so an
XSS (or full control) on a sibling subdomain can CSRF the main site even with SameSite cookies. RFC
6265bis itself says: still deploy CSRF tokens; SameSite alone is insufficient.

## Real-world: Grafana CVE-2022-21703 (jub0bs & abrahack, 2022)
Root cause: Grafana used ONLY `SameSite=Lax` as CSRF protection, so any SAME-SITE request could
CSRF it. Grafana believed it was safe because its API only accepts `application/json` (not
form-sendable, needs fetch -> CORS preflight blocks other origins). Bypass via a CORS-spec quirk:
- A MIME type = type/subtype; parameters. CORS "simple request" only checks type+subtype is one of
  `application/x-www-form-urlencoded` / `multipart/form-data` / `text/plain`; it does NOT restrict
  the PARAMETER.
- So `Content-Type: text/plain; application/json` is a SIMPLE request (type+subtype = text/plain),
  yet Grafana's `strings.Contains(contentType, "json")` dispatch treats it as JSON. No preflight.
- Then a same-site fetch (from an XSS or any `*.grafana-host` subdomain) performs the CSRF.
Lesson: SameSite=Lax + "JSON-only" is NOT sufficient; a same-site foothold + content-type-parameter
trick defeats it. Writeup: jub0bs.com/posts/2022-02-08-cve-2022-21703-writeup/

## Conclusion
Default SameSite=Lax is partial, not complete. Layer CSRF tokens + idempotent-safe-methods +
SameSite. SameSite surrenders the moment any same-site host is compromised.
```
