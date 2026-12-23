# Extract: PortSwigger Academy - What is prototype pollution (topic)

- **Vuln type / sub-variant:** Prototype pollution fundamentals (source -> sink -> gadget model); both client and server.
- **Target type:** Any JS app that recursively merges / clones / path-assigns user-controllable objects without key sanitization.
- **Recon signal:** A URL param / JSON key named `__proto__` (or `constructor[prototype]`) that, when injected, adds an inherited property visible on `Object.prototype`.
- **Root cause:** Merge assigns `targetObject.__proto__.x = v`; the engine treats `__proto__` as a getter for the prototype, so `x` lands on the shared `Object.prototype` and every object inherits it (unless it has its own `x`).
- **Exploitation steps:**
  1. Find a SOURCE that pollutes the prototype: URL query/fragment `?__proto__[evilProperty]=payload`, or JSON `{"__proto__":{"evilProperty":"payload"}}` via `JSON.parse()` then merge, or a web message.
  2. Find a GADGET: an undefined property the app/library reads and passes to a SINK unsanitized (e.g. a config option used to build a script `src`).
  3. Pollute that gadget property; the response/behavior changes maliciously.
- **Bypasses used:** data: URL to embed XSS directly in a script-src gadget: `?__proto__[transport_url]=data:,alert(1);//` (trailing `//` comments out the hardcoded suffix).
- **Impact:** Client-side DOM XSS; server-side RCE; config/behavior override. Standalone PP is often inert until a gadget exists.
- **Bounty:** n/a (reference).
- **Lesson / pattern:** PP needs all three of source + sink + gadget; a property is a gadget ONLY if it is undefined on the object (own property wins over the polluted prototype). Attack = pollute an undefined config property that reaches a sink.
- **Source:**
  - Title: What is prototype pollution?
  - Author: PortSwigger
  - URL: https://portswigger.net/web-security/prototype-pollution
  - Date: living doc (scraped 2026-12-23)
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/01-portswigger-academy-topic.md`
