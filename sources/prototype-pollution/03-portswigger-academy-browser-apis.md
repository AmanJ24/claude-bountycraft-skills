---
title: "Prototype pollution via browser APIs (Academy)"
author: PortSwigger
url: https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis
date_published: n/a
date_scraped: 2026-12-23
platform: portswigger
disclosed_report: none
bounty: not stated
vuln_class: prototype-pollution
---

<!-- Raw scraped text below. Source material, never copied verbatim into skills. -->

# Prototype pollution via browser APIs

Widespread PP gadgets exist in browser JS APIs themselves; functions that accept an options object can
be polluted like any other object. Exploiting these can bypass flawed developer defenses.

## fetch()
`fetch(url, options)` - the options object controls method, headers, body, etc. If the site leaves a
property undefined, PP can control it. Vulnerable example:
```
fetch('/my-products.json',{method:"GET"})
  .then(r => r.json())
  .then(data => {
     let username = data['x-username'];
     message.innerHTML = `My products. Logged in as <b>${username}</b>`;   // sink
  })
```
Attacker pollutes a `headers` property with a malicious `x-username` header:
`?__proto__[headers][x-username]=<img/src/onerror=alert(1)>`
Server-side that header sets the JSON's `x-username`, which reaches `innerHTML` -> DOM XSS.
You can control any undefined property of the fetch options object (also add a malicious `body`).

## Object.defineProperty()
Developers may try to block gadgets by defining a non-configurable, non-writable property:
```
Object.defineProperty(vulnerableObject, 'gadgetProperty', {configurable:false, writable:false})
```
But `defineProperty` takes a descriptor object. If they don't set a `value`, PP can pollute
`Object.prototype.value`; the descriptor inherits it, and the attacker-controlled value is assigned to
the "protected" property anyway. (Also `Object.prototype.configurable=true` can make a property
redefinable later -> potential sandbox escape.)

Lab: Client-side prototype pollution via browser APIs.
