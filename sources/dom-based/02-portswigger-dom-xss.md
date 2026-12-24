# DOM-based XSS | PortSwigger

Source URL: https://portswigger.net/web-security/cross-site-scripting/dom-based
Scraped: 2026-12-24

---

DOM XSS: JS takes data from an attacker source (e.g. the URL via window.location) and passes it to a sink supporting dynamic code execution (eval, innerHTML) -> arbitrary JS, account hijack.

## Testing
- Burp scanner finds most DOM XSS. Manual: use browser devtools (NOT View Source - it misses JS-made DOM changes).
- HTML sinks: put a random alphanumeric marker in the source (e.g. location.search), Ctrl+F the live DOM for it, identify context, refine payload to break out. Note: Chrome/Firefox/Safari URL-encode location.search and location.hash (so an XSS may not fire); old IE/Edge did not.
- JS execution sinks: your input may not appear in the DOM; use Ctrl+Shift+F to search all JS for the source, set a breakpoint, follow the value through variables to a sink.
- DOM Invader (Burp's browser extension) automates source->sink tracing.

## Sinks and payloads
- `document.write()` works with <script>: `document.write('... <script>alert(document.domain)</script> ...')`. (Lab: document.write sink via location.search; PRACTITIONER variant inside a <select>.)
- `innerHTML` rejects <script> and svg onload on modern browsers; use img/iframe + event handlers: `element.innerHTML='... <img src=1 onerror=alert(document.domain)> ...'`.

## Third-party sinks
- jQuery `attr()` on an anchor href from location.search: `?returnUrl=javascript:alert(document.domain)` fires when the link is clicked.
- jQuery `$()` selector + location.hash (hashchange handler): `$(location.hash)` historically HTML-injectable. Trigger hashchange without interaction via iframe: `<iframe src="https://vuln#" onload="this.src+='<img src=1 onerror=alert(1)>'">`. (jQuery >=1.9 blocks leading #, but the $() selector sink is still exploitable with full control from a non-# source.)
- AngularJS: with ng-app, JS runs inside `{{ }}` even without angle brackets/events (AngularJS expression/sandbox-escape lab).

## Reflected / stored DOM XSS
Source can originate server-side: reflected URL param echoed into a JS string then hit a sink (`eval('var data="reflected"')`), or stored data (`element.innerHTML = comment.author`). Reflected DOM XSS and Stored DOM XSS labs (PRACTITIONER).

## Main DOM-XSS sinks
`document.write(), document.writeln(), document.domain, element.innerHTML, element.outerHTML, element.insertAdjacentHTML, element.onevent`; jQuery: `add, after, append, animate, insertAfter, insertBefore, before, html, prepend, replaceAll, replaceWith, wrap, wrapInner, wrapAll, has, constructor, init, index, jQuery.parseHTML, $.parseHTML`.
