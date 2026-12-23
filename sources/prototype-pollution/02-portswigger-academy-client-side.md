---
title: "Client-side prototype pollution vulnerabilities (Academy)"
author: PortSwigger
url: https://portswigger.net/web-security/prototype-pollution/client-side
date_published: n/a
date_scraped: 2026-12-23
platform: portswigger
disclosed_report: none
bounty: not stated
vuln_class: prototype-pollution
---

<!-- Raw scraped text below. Source material, never copied verbatim into skills. -->

# Client-side prototype pollution (CSPP)

## Finding sources manually (trial and error)
1. Try injecting an arbitrary property via query string, URL fragment, and any JSON input:
   `vulnerable-website.com/?__proto__[foo]=bar`
2. In the browser console inspect `Object.prototype.foo` -> `"bar"` = polluted; `undefined` = failed.
3. If not added, try alternate notation: dot vs bracket: `vulnerable-website.com/?__proto__.foo=bar`
4. Repeat per candidate source. If neither works, try the constructor vector (below).

## DOM Invader (Burp built-in browser)
Automatically tests for PP sources as you browse, and scans for gadgets, and can even generate a DOM
XSS PoC in some cases. Far faster than manual (which means reading thousands of lines of minified lib
code). Finds sources and gadgets; recommended for third-party libraries.

## Finding gadgets manually
1. Read the source for properties used by the app or its libraries.
2. In Burp enable response interception; add a `debugger` statement at the start of the target script.
3. Load the page; execution pauses. In the console run:
```
Object.defineProperty(Object.prototype, 'YOUR-PROPERTY', {
  get() { console.trace(); return 'polluted'; }
})
```
4. Continue execution; if a stack trace appears, the property is read somewhere. Jump to that line,
   step through to see if it reaches a sink (`innerHTML`, `eval()`, script `src`, etc.).

## Prototype pollution via the constructor (bypass for __proto__ stripping)
A common defense strips keys named `__proto__`. But every object (unless prototype is null) has a
`constructor` property referencing its constructor function, and each constructor has a `prototype`
property. So `myObject.constructor.prototype` === `myObject.__proto__` === `Object.prototype`. This is
an alternative vector that never uses the string `__proto__`:
`...?constructor[prototype][gadget]=payload`

## Bypassing flawed key sanitization (non-recursive strip)
If sanitization strips `__proto__` only once (not recursively):
`vulnerable-website.com/?__pro__proto__to__.gadget=payload`
-> after one strip of the inner `__proto__` -> `?__proto__.gadget=payload` (valid source again).

## Prototype pollution in external libraries
Gadgets commonly live in imported third-party libraries. Use DOM Invader to find sources + gadgets.

Labs: DOM XSS via CSPP; DOM XSS via an alternative PP vector; CSPP via flawed sanitization; CSPP in
third-party libraries; CSPP via browser APIs (next page).
