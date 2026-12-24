# DOM-based open redirection | PortSwigger

Source URL: https://portswigger.net/web-security/dom-based/open-redirection
Scraped: 2026-12-24

---

Arises when a script writes attacker-controllable data into a sink that triggers cross-domain navigation. Example (unsafe location.hash):
```
let url = /https?:\/\/.+/.exec(location.hash);
if (url) { location = url[0]; }
```
An attacker crafts a URL that redirects another user to an arbitrary external domain.

## Impact
Credible phishing using the authentic domain + valid TLS cert (users don't notice the later redirect). If the attacker controls the START of the string passed to the redirect API, escalate to JavaScript injection via the `javascript:` pseudo-protocol -> arbitrary code. In modern apps, DOM open redirect is a primary vector for stealing OAuth 2.0 authorization codes / access tokens (cross-ref `oauth`).

## Sinks
`location, location.host, location.hostname, location.href, location.pathname, location.search, location.protocol, location.assign(), location.replace(), open(), element.srcdoc, XMLHttpRequest.open(), XMLHttpRequest.send(), jQuery.ajax(), $.ajax()`.
(Lab: DOM-based open redirection - PRACTITIONER.)

## Prevention
Don't set redirect targets from untrusted data; validate against an allowlist. See the URL validation bypass cheat sheet.
