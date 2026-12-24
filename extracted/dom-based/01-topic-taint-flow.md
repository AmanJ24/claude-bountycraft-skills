# Note: DOM-based vulnerabilities - taint flow (PS topic)

- **Vuln type / sub-variant**: The whole class - source -> sink taint flow in client-side JS (DOM XSS, open redirect, cookie manip, JS injection, link/web-message/storage/etc manipulation).
- **Target type**: Any client-side JS that reads attacker-controllable input and feeds a dangerous DOM API.
- **Recon signal**: JS that reads location/hash/search, document.cookie/referrer, window.name, storage, or postMessage, and writes to innerHTML/eval/location/document.write/etc.
- **Root cause**: Untrusted SOURCE flows to a dangerous SINK without validation/encoding, executed in the client session.
- **Exploitation**: Put a payload in a source (usually URL query/#fragment) so it reaches a sink. 16 sink->vuln pairs (DOM XSS=document.write, open redirect=window.location, cookie=document.cookie, JS injection=eval, doc-domain=document.domain, websocket-url=WebSocket(), link=element.src, web-message=postMessage, ajax-header=setRequestHeader, file-path=FileReader, client SQLi=ExecuteSql, storage=sessionStorage.setItem, xpath=document.evaluate, JSON=JSON.parse, dom-data=setAttribute, DoS=RegExp).
- **Bypasses**: Context-specific (break out of attribute/string); browser URL-encoding of location.search/hash can block some.
- **Impact**: Ranges from account takeover (DOM XSS) to phishing (open redirect) to session fixation (cookie).
- **Lesson**: Think in sources and sinks; the fix is to never let an untrusted source alter the value reaching a sink (allowlist/encode).
- **Source**: DOM-based vulnerabilities, PortSwigger, https://portswigger.net/web-security/dom-based, 2026-12-24.
