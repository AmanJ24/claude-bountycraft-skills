---
title: "Widespread prototype pollution gadgets"
author: Gareth Heyes (PortSwigger Research)
url: https://portswigger.net/research/widespread-prototype-pollution-gadgets
date_published: 2022-06-22
date_scraped: 2026-12-23
platform: portswigger
disclosed_report: none
bounty: not stated
vuln_class: prototype-pollution
---

<!-- Raw scraped text below. Source material, never copied verbatim into skills. -->

# Widespread prototype pollution gadgets (Heyes, 2022; DOM Invader CSPP launch)

CSPP needs a source (poison the prototype) + a gadget (poisoned prototype -> exploit). This post =
gadgets in browser APIs and common libraries.

## Browser JS API gadgets
- **fetch()** - undefined options props controllable: `Object.prototype.body="foo=bar"; fetch('/',
  {method:"POST"})`.
- **Object.defineProperty** - if no `value` in the descriptor, pollute `Object.prototype.value`:
```
Object.prototype.value='overwritten';
let o={property:"Existing"};
Object.defineProperty(o,'property',{configurable:false,writable:false});
o.property // "overwritten!" (even though not writable)
```
  Also polluting `configurable` makes a property redefinable later -> possible JS sandbox escape.
- **localStorage/sessionStorage** inherit from Object.prototype. If a site reads via a getter not
  `.get()`: `Object.prototype.foo='bar'; localStorage.foo // "bar"` (vulnerable), `localStorage.get(
  'foo')` not.

## Real library/analytics gadgets (DOM Invader found)
- **Google Analytics** - gadget `hitCallback` reaches a `setTimeout` sink -> DOM XSS on any site with
  this GA version + a CSPP source. Exploited on a game site.
- **Google Tag Manager** - gadget `sequence` ends in an `eval` sink; gadget `event_callback` ends in
  `setTimeout`. WordPress PoC:
  `https://es.wordpress.org/patterns/?__proto__[sequence]=alert(document.domain)-` (trailing `-`
  because the value lands in a JS expression next to an integer). Google declined to fix (customer
  responsibility).
- **Adobe Dynamic Tag Management** (documented by Sergey Bobrov / BlackFan client-side-prototype-
  pollution repo) - gadgets `cspNonce` and `bodyHiddenStyle` reach `innerHTML`; `trackingServerSecure`
  reaches `script.src` (host controllable) -> DOM XSS.

## Defense
Use null-prototype objects when calling browser APIs that accept object args; scan libraries for
gadgets before deploying.
