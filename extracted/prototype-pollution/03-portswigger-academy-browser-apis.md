# Extract: PortSwigger Academy - Prototype pollution via browser APIs

- **Vuln type / sub-variant:** CSPP gadgets built into browser JS APIs (fetch, Object.defineProperty); bypasses weak developer defenses.
- **Target type:** Client code that calls `fetch()` / `Object.defineProperty()` with a partial options/descriptor object (undefined properties).
- **Recon signal:** A `fetch()` call that omits `headers`/`body`; a `defineProperty` call with no `value` in the descriptor.
- **Root cause:** When a property of the options/descriptor object is undefined, the API inherits it from the polluted `Object.prototype`.
- **Exploitation steps:**
  1. `fetch()`: pollute `?__proto__[headers][x-username]=<img/src/onerror=alert(1)>`; the undefined `headers` option is inherited, the server reflects `x-username` into JSON, client writes it to `innerHTML` -> DOM XSS. Can also inject a `body`.
  2. `Object.defineProperty()`: pollute `Object.prototype.value`; a descriptor lacking `value` inherits it, so the "non-writable" property is set to the attacker value anyway. Polluting `configurable` makes a property redefinable (possible sandbox escape).
- **Bypasses used:** Defeats `Object.defineProperty(obj,prop,{writable:false})` defenses that forget to set `value`.
- **Impact:** DOM XSS; overwrite of properties that developers believed were locked; sandbox escape.
- **Bounty:** n/a (reference; lab).
- **Lesson / pattern:** Any browser API that takes an options object is a gadget surface. `defineProperty` without `value` is a defense that PP turns into an attack. Fix = pass null-prototype objects to these APIs.
- **Source:**
  - Title: Prototype pollution via browser APIs
  - Author: PortSwigger
  - URL: https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis
  - Date: living doc (scraped 2026-12-23)
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/03-portswigger-academy-browser-apis.md`
