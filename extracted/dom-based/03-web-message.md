# Note: Web message (postMessage) manipulation + source control (PS)

- **Vuln type / sub-variant**: DOM-based web-message vuln - attacker postMessage()s data to a vulnerable listener that forwards to a sink (-> DOM XSS, redirect, etc.).
- **Target type**: Apps with `window.addEventListener('message', ...)` (widgets, SSO popups, cross-iframe comms).
- **Recon signal**: A message event listener that uses e.data in a sink (innerHTML/eval/location) with no or weak e.origin check.
- **Root cause**: Missing/flawed ORIGIN verification + unsafe handling of e.data; WebSockets/postMessage not bound to a trusted sender.
- **Exploitation**:
  - No origin check: `<iframe src="//vuln" onload="this.contentWindow.postMessage('print()','*')">` -> eval(e.data).
  - JSON message to an innerHTML/location sink; `javascript:` URL variant.
  - Origin-check bypasses: `indexOf('site.com')>-1` -> `http://site.com.evil.net`; `endsWith('site.com')` -> `http://evilsite.com`; `null` origin via sandboxed iframe/data: URL.
- **Bypasses**: substring/startsWith/endsWith origin checks; targetOrigin "*".
- **Impact**: Cross-origin data theft (SOP breach), escalates to global DOM XSS / account takeover.
- **Lesson**: Verify e.origin against an exact allowlist (===), validate message shape, specify explicit targetOrigin when sending. Cross-ref cors, websockets.
- **Source**: Web message manipulation + Controlling the web message source, PortSwigger, https://portswigger.net/web-security/dom-based/web-message-manipulation , https://portswigger.net/web-security/dom-based/controlling-the-web-message-source, 2026-12-24.
