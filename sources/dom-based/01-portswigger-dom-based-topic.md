# DOM-based vulnerabilities | PortSwigger (topic)

Source URL: https://portswigger.net/web-security/dom-based
Scraped: 2026-12-24

---

The DOM is the browser's hierarchical representation of the page; JS manipulates its nodes/objects. DOM-based vulnerabilities arise when JS takes an attacker-controllable value (a SOURCE) and passes it into a dangerous function (a SINK), handling it unsafely in the client's session (taint flow).

## Sources (attacker-controllable)
`document.URL, document.documentURI, document.URLUnencoded, document.baseURI, location, document.cookie, document.referrer, window.name, history.pushState, history.replaceState, localStorage, sessionStorage, IndexedDB, Database`. Also reflected data, stored data, and web messages. Most common source = the URL via `location` (payload in query string or `#` fragment; sometimes the path for 404/PHP).

Example DOM open redirect:
```
goto = location.hash.slice(1)
if (goto.startsWith('https:')) { location = goto; }
```
Exploit: `https://innocent/example#https://evil-user.net` -> redirects victim.

## Sink -> vulnerability map
| Vuln | Example sink |
|---|---|
| DOM XSS | document.write() |
| Open redirection | window.location |
| Cookie manipulation | document.cookie |
| JavaScript injection | eval() |
| Document-domain manipulation | document.domain |
| WebSocket-URL poisoning | WebSocket() |
| Link manipulation | element.src |
| Web message manipulation | postMessage() |
| Ajax request-header manipulation | setRequestHeader() |
| Local file-path manipulation | FileReader.readAsText() |
| Client-side SQL injection | ExecuteSql() |
| HTML5-storage manipulation | sessionStorage.setItem() |
| Client-side XPath injection | document.evaluate() |
| Client-side JSON injection | JSON.parse() |
| DOM-data manipulation | element.setAttribute() |
| Denial of service | RegExp() |

## Prevention
No single fix. Best: don't let data from any untrusted source dynamically alter the value sent to a sink. If unavoidable, defend client-side: validate on an allowlist, or sanitize/encode (JS escaping + HTML encoding + URL encoding in the right order for the context).

## DOM clobbering
Advanced technique: inject HTML to manipulate the DOM and change JS behavior (e.g. an anchor overwriting a global used to build a dynamic script URL). See dedicated page.
