# Extract: PortSwigger Academy - Client-side prototype pollution

- **Vuln type / sub-variant:** Client-side PP (CSPP) -> DOM XSS; source hunting + gadget hunting + defense bypasses.
- **Target type:** Browser JS that parses the URL (query/hash) or JSON into an object and later reads config properties; apps using query-string parsers / merge libs / third-party scripts.
- **Recon signal:** After `?__proto__[foo]=bar`, the console shows `Object.prototype.foo === "bar"`.
- **Root cause:** Client merge/parse routines accept `__proto__`/`constructor` keys from URL or JSON.
- **Exploitation steps:**
  1. Inject `?__proto__[foo]=bar` (bracket) and `?__proto__.foo=bar` (dot) across query, fragment, JSON; check `Object.prototype.foo` in console. Repeat per source.
  2. Gadget hunt: set a `debugger` in the script, then `Object.defineProperty(Object.prototype,'PROP',{get(){console.trace();return 'polluted'}})`; continue and watch for a stack trace -> step to the sink (`innerHTML`, `eval`, script.src).
  3. Or use DOM Invader (Burp browser) to auto-find sources + gadgets and auto-generate a DOM XSS PoC.
- **Bypasses used:**
  - `__proto__` stripped -> `constructor[prototype][gadget]=payload` (constructor vector; `obj.constructor.prototype === obj.__proto__`).
  - Non-recursive key strip -> `?__pro__proto__to__.gadget=payload` collapses to `?__proto__.gadget=payload`.
- **Impact:** DOM XSS (full client-side compromise, session/ATO when chained).
- **Bounty:** n/a (reference; labs).
- **Lesson / pattern:** Try BOTH dot and bracket notation and BOTH `__proto__` and `constructor.prototype`; weak defenses (single strip, __proto__-only) are routinely bypassable. Let DOM Invader read the minified libs for you.
- **Source:**
  - Title: Client-side prototype pollution vulnerabilities
  - Author: PortSwigger
  - URL: https://portswigger.net/web-security/prototype-pollution/client-side
  - Date: living doc (scraped 2026-12-23)
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/02-portswigger-academy-client-side.md`
