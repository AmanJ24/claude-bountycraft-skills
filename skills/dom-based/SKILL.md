---
name: dom-based
description: >-
  Find and exploit DOM-based (client-side) vulnerabilities: DOM XSS
  (document.write/innerHTML/eval, jQuery, AngularJS, reflected and stored),
  DOM-based open redirection, cookie manipulation, web-message/postMessage
  abuse, and DOM clobbering, plus client-side template injection, client-side
  prototype pollution, and tabnabbing. Use when JavaScript reads an
  attacker-controllable source (URL/hash, referrer, window.name, cookies,
  storage, postMessage) and writes it to a dangerous sink in the browser.
---

# DOM-based vulnerabilities

## Core idea
A DOM-based vulnerability is a client-side TAINT FLOW: JavaScript takes an attacker-controllable value
(a SOURCE) and passes it into a dangerous DOM API (a SINK) without validation or encoding, so the unsafe
handling happens in the victim's browser, in their session. The server may never see the payload (e.g. a
`#` fragment). Find the source, find the sink, prove the path, and let the sink's context pick the payload.

## 1. Recognize it
- A URL value (query, `#` fragment, sometimes the path) appears in the LIVE DOM or drives navigation.
- Client-side JS that references `location`, `location.hash`, `location.search`, `document.referrer`,
  `window.name`, `document.cookie`, `localStorage`/`sessionStorage`, or a `message` event listener.
- Sinks nearby: `innerHTML`/`outerHTML`/`insertAdjacentHTML`, `document.write(ln)`, `eval`/`Function`/
  `setTimeout("...")`, `location`/`location.href`/`location.assign`/`open`, `document.cookie`,
  `script.src`, `element.setAttribute`, jQuery `$()`/`.html()`/`.attr()`.
- SPAs, widgets, SSO popups, jQuery/AngularJS/Vue apps, "returnUrl"/"next" redirect logic.

## 2. Where it hides
Client-side search/filter/scroll (hashchange), redirect handlers, cross-iframe/postMessage comms, SSO and
OAuth callback handling (open redirect -> token theft), user HTML passed through a sanitizer (DOM
clobbering), template rendering of user input (CSTI), and anything reading cookies/storage/window.name.

## 3. Test methodology (source -> sink)
1. **Enumerate sources and sinks**: Burp scanner / DOM Invader, or statically scan the bundled JS.
   In Chrome devtools, `Ctrl+Shift+F` searches all JS for a source (e.g. `location`); set breakpoints
   and follow the value through variables to a sink. (Do NOT use "View Source" for DOM bugs; it misses
   JS-made DOM changes.)
2. **Marker-trace**: put a unique alphanumeric marker in each source (`#MARK`, `?q=MARK`,
   `window.name=MARK`). `Ctrl+F` the LIVE DOM and watch the JS traces for where it lands; note the
   context (HTML text, attribute, JS string).
3. **Refine to the context** and fire the matching payload (per-vuln details in the references):
   - DOM XSS -> `references/dom-xss.md`
   - web messages / postMessage -> `references/web-messages-and-clobbering.md`
   - DOM clobbering -> `references/web-messages-and-clobbering.md`
   - open redirect / cookie / CSTI / client-side prototype pollution / tabnabbing ->
     `references/redirect-cookie-and-chains.md`
   - full source/sink map -> `references/sources-and-sinks.md`
   - payload families -> `references/payloads.md`
4. **Confirm execution in a real browser** (the sink + context decide the payload). For postMessage,
   test from a page on a SEPARATE origin and check whether the receiver validates `event.origin` and the
   message shape.
5. Only test accounts/targets you are authorized for.

## 4. Known bypass / evasion patterns (summary)
- **Browser URL-encoding**: Chrome/Firefox/Safari URL-encode `location.search`/`location.hash`; prefer
  the fragment or another source, or a context that survives encoding.
- **innerHTML** rejects `<script>` and `svg onload`: use `<img src=1 onerror=...>` / `<iframe>`.
- **jQuery hashchange**: trigger without interaction via `<iframe src="//vuln#" onload="this.src+='...'">`.
- **postMessage origin checks**: `indexOf`/`startsWith`/`endsWith` are bypassable
  (`site.com.evil.net`, `evilsite.com`); `null` origin via a sandboxed iframe / `data:` URL.
- **Open redirect -> JS injection**: if you control the start of the string, use `javascript:` (and
  `%09`/`%0a`/`//`/`\\` scheme obfuscation).
- **DOM clobbering** gets past a sanitizer that keeps `id`/`name`; clobber `attributes` to defeat an
  attribute-blacklist filter.
Full lists: `references/payloads.md` and the per-vuln references.

## 5. Common false positives
- A marker reflected in the DOM but **HTML-encoded / in a safe text context** (no breakout) -> not XSS.
- An open redirect that only accepts **same-origin / relative** targets, or strips the scheme.
- A `message` listener that **does** validate `event.origin` with an exact match and a known message shape.
- Cookie writes that are not reflected and control nothing security-relevant.
- A sink fed only by **server-trusted, non-attacker** data.

## 6. Reporting
Give the exact source, the source->sink path (the JS line/variable chain, or a DOM Invader trace), the
crafted URL / attacker page, and execution proof (`alert(document.domain)`, a stolen token, a redirect
to your domain). State impact: account takeover (DOM XSS), credential/OAuth-token theft (open redirect),
cross-origin data theft or XSS (postMessage), session fixation (cookie), filter/XSS bypass (clobbering).
Note you used only your own accounts and an authorized scope. Prevention in
`references/reporting-and-prevention.md`.

## 7. Sources
See `sources.md` (PortSwigger DOM-based topic + DOM XSS + web-message manipulation + controlling the
web-message source + DOM clobbering + open redirection + cookie manipulation; OWASP Hunting payloads).
Cross-ref skills: `xss`, `prototype-pollution`, `cors`, `oauth`, `websockets`, `csrf`.
