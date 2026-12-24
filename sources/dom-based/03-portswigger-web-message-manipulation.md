# Web message manipulation | PortSwigger

Source URL: https://portswigger.net/web-security/dom-based/web-message-manipulation
Scraped: 2026-12-24

---

Web message vulns arise when a script sends attacker-controllable data as a web message (postMessage) to another document in the browser. An attacker builds a page that, when visited, makes the victim's browser send a web message with attacker-controlled data.

Sink: `postMessage()` can lead to vulnerabilities if the RECEIVING event listener handles the incoming data unsafely.

Prevention: don't send web messages containing untrusted data; always specify an explicit targetWindow/targetOrigin for cross-origin messages; and (most important) robustly verify the ORIGIN of incoming messages. See "Controlling the web message source" for using web messages as a source.
