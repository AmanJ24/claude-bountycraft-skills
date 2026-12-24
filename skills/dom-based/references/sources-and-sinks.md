# Sources, sinks, and the taint-flow map

## Sources (attacker-controllable)
`document.URL`, `document.documentURI`, `document.URLUnencoded`, `document.baseURI`, `location` (and
`.href/.search/.hash/.pathname`), `document.cookie`, `document.referrer`, `window.name`,
`history.pushState`, `history.replaceState`, `localStorage`, `sessionStorage`, `IndexedDB`, `Database`.
Plus: reflected data (server echoes a param into the response), stored data, and WEB MESSAGES
(postMessage). The URL (via `location`) is the most common; payload goes in the query string or `#`
fragment (sometimes the path on 404/PHP pages).

## Sink -> vulnerability map
| DOM-based vulnerability | Example sink |
|---|---|
| DOM XSS | `document.write()`, `innerHTML`, `eval()` |
| Open redirection | `window.location` / `location.assign()` / `location.replace()` / `open()` |
| Cookie manipulation | `document.cookie` |
| JavaScript injection | `eval()`, `Function()`, `setTimeout("...")` |
| Document-domain manipulation | `document.domain` |
| WebSocket-URL poisoning | `WebSocket()` |
| Link manipulation | `element.src` / `element.href` |
| Web message manipulation | `postMessage()` (and the receiving listener) |
| Ajax request-header manipulation | `setRequestHeader()` |
| Local file-path manipulation | `FileReader.readAsText()` |
| Client-side SQL injection | `ExecuteSql()` |
| HTML5-storage manipulation | `sessionStorage.setItem()` / `localStorage.setItem()` |
| Client-side XPath injection | `document.evaluate()` |
| Client-side JSON injection | `JSON.parse()` |
| DOM-data manipulation | `element.setAttribute()` |
| Denial of service | `RegExp()` (catastrophic backtracking) |

## DOM-XSS sinks (the dangerous ones)
`document.write()`, `document.writeln()`, `document.domain`, `element.innerHTML`, `element.outerHTML`,
`element.insertAdjacentHTML`, `element.onevent`. jQuery: `add, after, append, animate, insertAfter,
insertBefore, before, html, prepend, replaceAll, replaceWith, wrap, wrapInner, wrapAll, has, constructor,
init, index, jQuery.parseHTML, $.parseHTML`.

## Open-redirect sinks
`location`, `location.host`, `location.hostname`, `location.href`, `location.pathname`, `location.search`,
`location.protocol`, `location.assign()`, `location.replace()`, `open()`, `element.srcdoc`,
`XMLHttpRequest.open()/send()`, `jQuery.ajax()` / `$.ajax()`.

## Finding the flow
- Burp scanner catches most DOM XSS; DOM Invader (Burp's browser) traces source->sink live.
- Manual: devtools `Ctrl+Shift+F` across JS for a source, breakpoint, follow to a sink; `Ctrl+F` the
  live DOM for an injected marker. Never rely on "View Source".
- Static: grep the bundled/minified JS for sink names and source names.
