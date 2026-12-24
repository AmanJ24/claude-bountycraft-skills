# DOM-based cookie manipulation | PortSwigger

Source URL: https://portswigger.net/web-security/dom-based/cookie-manipulation
Scraped: 2026-12-24

---

Arises when a script writes attacker-controllable data into a cookie value (turning a normally-safe type into a source). Example:
```
document.cookie = 'cookieName='+location.hash.slice(1);
```
An attacker crafts a URL that, when visited, sets an arbitrary cookie value in the victim. Low-severity alone, but a chain primitive: if the site later reflects the cookie value without HTML-encoding, this becomes stored/reflected XSS.
(Lab: DOM-based cookie manipulation - PRACTITIONER.)

## Impact
Depends on the cookie's role: force unintended behavior (e.g. prod vs demo mode), or SESSION FIXATION (set the cookie to an attacker-known valid token, then hijack the victim's session). A cookie-manipulation flaw can attack the vulnerable site AND any site under the same parent domain.

## Sink
`document.cookie`.

## Prevention
Don't write cookies from untrusted data; HTML-encode anywhere cookie values are reflected.
