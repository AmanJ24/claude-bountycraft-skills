# Recognizing prototype pollution and its sources

## The mechanism in one paragraph
Ordinary JS objects inherit from `Object.prototype`. Reading `obj.x` searches `obj`, then
`obj.__proto__`, up the chain. `__proto__` is an accessor that returns the object's prototype, so
`obj.__proto__.x = v` writes `v` onto the shared prototype, and every object without its own `x` now
inherits it. `constructor.prototype` is the same object by another path (`obj.constructor.prototype ===
obj.__proto__`). Pollution happens when attacker-controlled keys flow into a routine that assigns by
those keys without filtering them.

## The three ingredients (all required)
1. **Source** - input that lets you add a property to a prototype.
2. **Gadget** - a property the app reads WHEN UNDEFINED and passes somewhere sensitive.
3. **Sink** - where the gadget property does damage (DOM XSS sink, authz check, config option, command).

If any is missing, there is no exploit. A property defined as an OWN property of the object is never a
gadget (own shadows inherited). An object with a null prototype inherits nothing.

## The code shapes that create a source (Arteau's three conditions)
- **Recursive merge**: `merge(target, JSON.parse(userInput))` - lodash `merge`/`defaultsDeep`/`mergeWith`,
  jQuery `$.extend(true, {}, userObj)`, hand-rolled deep-merge, `Object.assign`-style deep copies.
- **Property assignment by path**: `obj[a][b] = c` where the attacker controls `a`/`b` (set `a` to
  `__proto__`). Includes `_.set(obj, path, val)`, superjson `referentialEqualities`, config setters.
- **Object clone**: deep clone routines that re-create keys including `__proto__`.

## Sources by surface
**Client-side (CSPP):**
- URL query string parsed into an object: `?__proto__[foo]=bar`, `?__proto__.foo=bar`,
  `?constructor[prototype][foo]=bar`. SPA routers and query-string parsers (`deparam`, `qs`) are prime.
- URL fragment / `location.hash` parsed the same way.
- `JSON.parse(x)` of a message/body then merged. `JSON.parse('{"__proto__":{"foo":"bar"}}')` yields an
  object with a real own `__proto__` key (unlike an object literal), so the later merge pollutes.
- `postMessage` / web messages carrying JSON.

**Server-side (SSPP):**
- A JSON request body deep-merged into an object: `{"__proto__":{"foo":"bar"}}`. Update-profile,
  settings, bulk-import, GraphQL mutation, RPC/serialization layers.
- Serialization libraries with path-assign features (superjson `referentialEqualities`).
- Query strings with `qs`/Express `allowDots`/`extended` parsing on the server.

## Confirming a source
- **Client-side (instant, reversible):** inject, then in the console check `Object.prototype.foo`.
  `"bar"` = polluted; `undefined` = not. Try bracket AND dot, and `constructor.prototype` if `__proto__`
  is filtered. Refresh to reset.
- **Server-side (indirect, must be safe):** see `server-side-detection.md`. Use only non-destructive,
  reversible probes on anything you do not own, because the pollution persists for the Node process life
  and destructive probes DoS the whole app.

## Filter bypasses for the source
- `__proto__` blocked -> `constructor[prototype][x]` / `constructor.prototype.x`.
- Non-recursive single strip of `__proto__` -> `__pro__proto__to__.x` collapses back to `__proto__.x`.
- Try both dot and bracket notation (parsers differ on which reaches the prototype).
- `--disable-proto=delete`/`=throw` in Node removes `__proto__` but the `constructor.prototype` vector
  still works.

## Crafting the payload (a gotcha when sending it programmatically)
When you build a JSON body in code, remember that in JavaScript (and some other languages) `__proto__`
inside an **object literal** is special: `{"__proto__": {...}}` sets the object's prototype, so it is NOT
an own key, and `JSON.stringify()` of it **silently omits `__proto__`** - you send a body with no
pollution and nothing happens. Build the JSON as a **literal string** instead:
`'{"field":"x","__proto__":{"isAdmin":true}}'`. In Burp's raw request editor this is a non-issue (you
type the literal JSON); it bites only when you generate the body via an object literal + serialize. Over
the wire the server's `JSON.parse` then produces a real own `__proto__` key that its merge pollutes. The
same applies to the `constructor.prototype` vector (safe to build via object literal, but keep it literal
for consistency).

## Tooling
- **DOM Invader** (Burp's built-in browser) auto-detects CSPP sources and scans for gadgets, sometimes
  auto-generating a DOM XSS PoC. The fastest path on real sites with minified libraries.
- **Server-Side Prototype Pollution Scanner** (portswigger BApp) and doyensec's gadget scanner automate
  SSPP source discovery with the safe probes.
