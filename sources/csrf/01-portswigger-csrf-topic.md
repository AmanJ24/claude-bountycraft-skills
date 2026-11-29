# PortSwigger - Cross-site request forgery (CSRF) topic
Source: https://portswigger.net/web-security/csrf
Scraped: 2026-11-29

## What is CSRF
A web vulnerability that lets an attacker induce users to perform actions they do not intend.
It partly circumvents the same-origin policy (SOP prevents sites reading each other's responses,
but does NOT prevent one site causing requests to another that carry the victim's cookies).

## Three conditions required for CSRF
1. **A relevant action** the attacker wants to induce (privileged action, or any action on the
   user's own data, e.g. change password/email).
2. **Cookie-based session handling** - the app relies SOLELY on session cookies to identify the
   user; no other token/mechanism tracks or validates the request. (Also arises with HTTP Basic
   auth and certificate-based auth - any credential the browser auto-adds.)
3. **No unpredictable request parameters** - the request has no value the attacker cannot
   determine/guess (e.g. a function needing the existing password is NOT vulnerable).

## Classic example (change email)
```
POST /email/change HTTP/1.1
Host: vulnerable-website.com
Content-Type: application/x-www-form-urlencoded
Cookie: session=yvthwsztyeQkAPzeQ5gHgTvlyxHfsAfE

email=wiener@normal-user.com
```
PoC: auto-submitting form:
```
<form action="https://vulnerable-website.com/email/change" method="POST">
  <input type="hidden" name="email" value="pwned@evil-user.net" />
</form>
<script>document.forms[0].submit();</script>
```
Victim visits attacker page -> browser auto-adds session cookie (if SameSite not blocking) ->
server treats it as the victim's request -> email changed -> attacker triggers password reset ->
ATO.

## Delivery
Same as reflected XSS: host malicious HTML on attacker site, lure victim (email/social/link), or
plant it in a popular site (a comment). GET-based CSRF can be a single self-contained URL on the
vulnerable domain, no external site needed:
```
<img src="https://vulnerable-website.com/email/change?email=pwned@evil-user.net">
```

## Building the PoC
Burp Suite Pro: right-click request -> Engagement tools -> Generate CSRF PoC (adds everything but
cookies, which the browser adds). Tweak options for quirky requests.

## Common defenses (and that they can be bypassed)
- **CSRF tokens** - unique, secret, unpredictable value generated server-side, shared with client,
  required on sensitive actions. Hardest to forge if implemented correctly.
- **SameSite cookies** - browser mechanism deciding when a site's cookies are sent on cross-site
  requests. Since 2021 Chrome enforces `Lax` by default (proposed standard).
- **Referer-based validation** - verify the request came from the app's own domain via the Referer
  header. Generally LESS effective than CSRF token validation.

## Lab ladder (the three bypass subsections, driving the eval)
- **Bypassing token validation**: no-defense; token validation depends on request method (GET skips
  check); depends on token being present (omit the param); token not tied to user session; token
  tied to a non-session cookie; token duplicated in cookie (double-submit forgeable).
- **Bypassing SameSite restrictions**: Lax bypass via method override (`_method=POST` on a GET-only
  Lax window); Strict bypass via client-side redirect (an on-site redirect gadget makes the final
  request same-site); Strict bypass via sibling domain (XSS/websocket on a sibling same-site host);
  Lax bypass via cookie refresh (force a re-auth so the cookie is < 2 min old and Lax lets it ride
  on a top-level POST).
- **Bypassing Referer-based defenses**: Referer validation depends on header being present (suppress
  it with `<meta name="referrer" content="no-referrer">`); broken Referer validation (put the
  expected domain in a place the naive substring check accepts, e.g. `?vulnerable-website.com` or as
  a subdomain of attacker).
```
