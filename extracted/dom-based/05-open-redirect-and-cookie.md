# Note: DOM open redirection + cookie manipulation (PS)

- **Vuln type / sub-variant**: DOM open redirect (navigation sink) and DOM cookie manipulation (document.cookie sink) - often chain primitives.
- **Target type**: Client-side "returnUrl"/"next" redirect logic; JS that writes URL data into document.cookie.
- **Recon signal**: `location = <url from hash/search>`; regex-extracted URL assigned to location; `document.cookie = 'x='+location.hash.slice(1)`.
- **Root cause**: Untrusted source written to a navigation sink or a cookie value without validation.
- **Exploitation**:
  - Open redirect: `location.hash` matched by `/https?:\/\/.+/` then assigned to location -> `#https://evil`. If attacker controls the START of the string, escalate with `javascript:` -> JS injection. Sinks: location(.href/.replace/.assign), open(), element.srcdoc, XHR.open.
  - Cookie manip: craft a URL that sets an arbitrary cookie; if the app reflects the cookie unencoded -> stored/reflected XSS; or SESSION FIXATION (set a known valid token). Affects the site and any sibling under the parent domain.
- **Bypasses**: URL-validation bypasses (javascript:, data:, `%09`/`%0a` in scheme, `\\`, `//host`).
- **Impact**: Open redirect: credible phishing; in OAuth, STEAL authorization codes/tokens (primary vector). Cookie: session fixation, chained XSS.
- **Lesson**: Don't set redirect targets or cookies from untrusted data; allowlist; HTML-encode reflected cookies. Cross-ref oauth, xss.
- **Source**: DOM-based open redirection + DOM-based cookie manipulation, PortSwigger, https://portswigger.net/web-security/dom-based/open-redirection , https://portswigger.net/web-security/dom-based/cookie-manipulation, 2026-12-24.
