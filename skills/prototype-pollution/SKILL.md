---
name: prototype-pollution
description: Use when a JavaScript application (browser or Node.js) merges, clones, or path-assigns attacker-controllable data into an object without sanitizing keys, so that a special key (__proto__, constructor.prototype, constructor[prototype]) reaches and modifies a shared prototype (usually Object.prototype) and every later object inherits the injected property. Covers client-side prototype pollution (CSPP) from URL query/fragment, JSON.parse, or web messages into a gadget (script src, innerHTML, eval, setTimeout, fetch options, Object.defineProperty, localStorage, library/analytics gadgets in Google Analytics / Google Tag Manager / Adobe DTM) leading to DOM XSS, and server-side prototype pollution (SSPP) from a merged JSON body into a gadget leading to privilege escalation, behavior/config override, DoS, or remote code execution (child_process fork/execSync, NODE_OPTIONS with --require /proc/self/environ or /proc/self/cmdline or --import data:, and AST injection in template engines Handlebars/Pug). Includes safe non-destructive black-box SSPP detection (status / json-spaces / charset / OAST probes), the constructor and non-recursive-strip filter bypasses, and the read-side prototype-chain lookup bypass that LOOKS like pollution but writes nothing. Research/methodology only: it does not send requests to live targets.
---

# Prototype Pollution

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's prototype-pollution
topic plus its client-side, browser-APIs and server-side sections and ~15 labs; three Gareth Heyes
PortSwigger Research papers: "Server-side prototype pollution: black-box detection without the DoS",
"Widespread prototype pollution gadgets", and "Exploiting prototype pollution in Node without the
filesystem"; HackTricks' NodeJS prototype pollution page; and two foundational real RCE chains: Michał
Bentkowski's Kibana CVE-2019-7609 and Paul Gerste / Sonar's Blitz.js CVE-2022-23631, with the jQuery
CVE-2019-11358 and lodash CVE-2018-3721 / CVE-2019-10744 library bugs). Every pattern traces to
`sources.md`.

**The one idea:** in JavaScript every object inherits properties from a shared **prototype**
(`Object.prototype` for ordinary objects). If attacker-controlled data flows into a routine that
**recursively merges, clones, or path-assigns** it into an object **without sanitizing keys**, a key of
`__proto__` (or `constructor.prototype`) makes the assignment land on the shared prototype instead of
the target object. From then on **every object in the runtime inherits the injected property** unless it
has its own. That is inert by itself. It becomes an exploit only when the app (or a library) later
**reads an undefined property off one of those objects and passes it to a sink**. So prototype pollution
is always three parts: a **source** (poison the prototype), a **gadget** (an undefined property the app
reads and trusts), and a **sink** (where that property does something dangerous).
**Exploit = pollute an undefined property that reaches a sink -> client-side that sink is a DOM XSS
sink; server-side it is privilege logic, a config option, or a command-execution gadget.**

Two worlds, same mechanism:
- **Client-side (CSPP)**: source is the URL (query/fragment), `JSON.parse`, or a web message; gadget +
  sink are in page/library JS; impact is usually **DOM XSS**. You can inspect the result instantly in
  the console (`Object.prototype.x`) and reset by refreshing.
- **Server-side (SSPP)**: source is a JSON body deep-merged into an object (lodash `merge`,
  `defaultsDeep`, body-parser, config loaders); gadget + sink are in Node core or a dependency; impact
  ranges from `isAdmin` **privilege escalation** to **RCE**. You cannot see the object, pollution
  **persists for the whole Node process**, and naive probes cause **DoS**, so detection must be safe and
  reversible.

**A property is a gadget only if it is undefined on the object.** An own property shadows the polluted
prototype, so pollution has no effect there. A site that builds objects with `Object.create(null)` or
sets the prototype to `null` inherits nothing and is not pollutable through that object.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Server-side
pollution persists for the life of the Node process and real probes can DoS the whole site, and an RCE
gadget reaches real infrastructure, so prove any of this only on a sanctioned lab or a target you own,
using the non-destructive probes in `references/server-side-detection.md`, and never run a destructive
probe or an RCE payload against a site you do not control. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "get an attacker property onto a shared prototype and reach a gadget".
The **DOM XSS payload** a CSPP gadget distributes (the `innerHTML`/`eval`/`script.src` execution) is the
`xss` skill; here it is the gadget's sink. The **command-execution** an SSPP gadget reaches overlaps
`os-command-injection` (the `child_process` sink). superjson and other serializers that pollute are the
native-format twin of `insecure-deserialization`. Privilege flips via `isAdmin` overlap
`access-control`/`business-logic`. The **read-side prototype-chain lookup bypass** (a bracket-key
dictionary with a truthiness check that returns truthy for an inherited `__proto__`/`toString`) LOOKS
like pollution but writes nothing: it is a distinct bug, flagged in section 5.

## 1. Recognize it

A prototype pollution candidate needs (a) attacker-controlled keys flowing into a merge/clone/path-set,
and (b) somewhere the app reads an undefined property and trusts it. Tells:
- **A source you can reach**: a URL parsed into an object (`?a[b]=c` style params, SPA routers,
  `location.hash`), a `JSON.parse` of a request/message body, or a JSON API body that is merged into an
  existing object (update-profile, settings, RPC).
- **Client-side confirmation is instant**: after `?__proto__[foo]=bar` (and `?__proto__.foo=bar`), the
  console shows `Object.prototype.foo === "bar"`. Try BOTH bracket and dot notation.
- **Server-side confirmation is indirect and must be safe**: a POST/PUT JSON endpoint that echoes the
  object (reflection), or a reversible config-change probe (`status`, `json spaces`, charset) that
  flips server behavior, or an OAST ping. Never a destructive probe on a target you do not own.
- **A library/framework known to be pollutable**: old lodash (`merge`/`defaultsDeep`), jQuery
  `$.extend(true,...)`, superjson, Express < 4.17.4, template engines (Handlebars/Pug) behind a merge.

Use **DOM Invader** (Burp's browser) to auto-find CSPP sources and gadgets, and the **Server-Side
Prototype Pollution Scanner** Burp extension for SSPP. Always try the `constructor.prototype` vector too.

## 2. Where it hides

Client-side: SPA frameworks and routers that turn the URL into an object, query-string parsers
(`deparam`, `qs`, `jquery.deparam`), `$.extend` deep copies, option-merge in any imported library, and
the near-ubiquitous analytics/tag scripts (**Google Analytics** `hitCallback`, **Google Tag Manager**
`sequence`/`event_callback`, **Adobe DTM** `cspNonce`/`trackingServerSecure`), plus browser APIs that
take an options object (`fetch`, `Object.defineProperty`) and `localStorage`/`sessionStorage`.
Server-side: any Node/Express endpoint that deep-merges or clones a JSON body into an object
(update-user, settings, bulk import, GraphQL, RPC/serialization layers like superjson), config loaders,
and anything that later spawns a child process or renders a template from a merged object. The best
targets both let you poison the prototype AND read an undefined property into a sink.

## 3. Test methodology

1. **Find a source.** Client-side: inject `__proto__[x]=y` / `__proto__.x=y` (and the
   `constructor[prototype][x]=y` variant) via query, fragment, and any JSON; confirm in the console.
   Server-side: send `{"__proto__":{"x":"y"}}` (or `constructor.prototype`) in a merged JSON body.
2. **Confirm safely.** Client-side: read `Object.prototype.x`. Server-side: use a NON-destructive,
   reversible probe from `references/server-side-detection.md` (JSON-spaces indentation, obscure
   `status` code, UTF-7 charset, exposed-headers, or an OAST interaction). Never use the DoS-causing
   probes (`encoding`, `expect`, Object.keys override) on a target you do not own.
3. **Find a gadget.** Client-side: `Object.defineProperty(Object.prototype,'PROP',{get(){console.trace()
   ;return 'polluted'}})` then browse and watch the stack trace reach a sink, or let DOM Invader do it,
   or reach for the known analytics gadgets. Server-side: hunt for `isAdmin`-style authz properties,
   config options that change behavior, or a request that asynchronously spawns a child process (watch
   for it with an OAST payload).
4. **Build the exploit.** Client-side: point the gadget at a DOM XSS sink (`script.src` via a data:
   URL, `innerHTML` via `<img onerror>`, `eval`, `setTimeout`). Server-side: flip a privilege property,
   or chain to RCE via a `child_process` options gadget (`fork` `execArgv`, `execSync` `shell`+`input`,
   or `NODE_OPTIONS`), or AST injection in a template engine.
5. **Prove impact** on a real object/flow, not just the polluted prototype, and (server-side) show the
   async sink firing. Clean up: client-side pollution clears on refresh; server-side cannot be reset
   without a process restart, so do not pollute a shared property on anything but a lab/owned target.

## 4. Known techniques (summary)

**Sources:** URL query/fragment, `JSON.parse` + merge, web messages (client); deep-merge of a JSON body
(lodash `merge`/`defaultsDeep`, body-parser, config loaders), path-assign (`obj[a][b]=c`, superjson
`referentialEqualities`, `_.set`), clone (server).

**Vectors / filter bypasses:** `__proto__`; `constructor[prototype]` when `__proto__` is blocked;
non-recursive strip `__pro__proto__to__` -> `__proto__`; both dot and bracket notation; constructor
also defeats `--disable-proto=delete`.

**Client-side gadgets -> DOM XSS:** config `transport_url`/`trackingServerSecure` -> `script.src`;
`cspNonce`/fetch `x-username` -> `innerHTML`; GTM `sequence` -> `eval`; GA `hitCallback` / GTM
`event_callback` -> `setTimeout`; `fetch` undefined `headers`/`body`; `Object.defineProperty` descriptor
without `value`/`configurable`; `localStorage.foo` getter; array-index and `ownerDocument.body.innerHTML`
pollution. Detail in `references/client-side-gadgets-and-dom-xss.md`.

**Server-side detection (safe):** property reflection; `status` override (400-599); `json spaces`
indentation; charset UTF-7; exposed-headers; OPTIONS/HEAD; JSON-reflection; immutable-prototype generic
test; OAST. Detail in `references/server-side-detection.md`.

**Server-side RCE gadgets:** `child_process.fork().execArgv=["--eval=..."]`; `execSync` `shell=vim` +
`input`; `NODE_OPTIONS=--require /proc/self/environ` + planted env var (Kibana);
`NODE_OPTIONS=--require /proc/self/cmdline` + `argv0` + `shell=/proc/self/exe` (Blitz.js, modern Node);
`NODE_OPTIONS=--import=data:text/javascript,...` (Node >= 19, no file); AST injection in Handlebars
(`type=Program`) / Pug (`block`). Detail in `references/server-side-rce-gadgets.md`.

**Impact:** DOM XSS (mass, when the source is a shareable URL); privilege escalation; config/behavior
override; DoS; RCE.

## 5. Common false positives

- **Read-side prototype-chain lookup bypass (not pollution).** A plain object used as a dictionary with
  an attacker-controlled bracket key and a truthiness check (`if (map[userInput])`) returns a truthy
  inherited value for `__proto__`, `toString`, `constructor`, etc. Nothing is written to any prototype;
  `in`, `Reflect.has` and `!== undefined` are all still bypassed. It is a real bug (OTP/authz bypass)
  but it is NOT prototype pollution; report it as an insecure object-as-map lookup. Fix: `Object.hasOwn`
  / `Map`.
- **Pollution with no gadget.** You set `Object.prototype.x` but nothing reads `x` into a sink. Inert
  until you find a gadget; not yet a vulnerability.
- **Own property shadows the gadget.** The property is defined directly on the object, so your polluted
  prototype version is ignored. Not exploitable there.
- **Null-prototype object.** `Object.create(null)` / `{__proto__:null}` objects inherit nothing, so a
  `__proto__` key is just a normal property (and a `__proto__` write does nothing). No pollution.
- **Client-only reflection with no sink.** `?__proto__[x]=y` pollutes the prototype but the value never
  reaches HTML/JS execution. No XSS.
- **A detection probe fired but you cannot turn it off** (server-side `expect`/`encoding`): you may have
  caused a persistent change or DoS, not a clean finding. Use only reversible probes.

## 6. Reporting

Lead with the **source** (the exact parameter / JSON key and the merge/clone/path-assign that accepts
`__proto__`), the **confirmation** (console `Object.prototype.x` for CSPP; a reversible behavior-change
probe or OAST for SSPP), the **gadget** (the undefined property the app reads), and the **sink + impact**
(DOM XSS with the executing payload; privilege flip; or RCE with the child-process chain). Show the full
request/URL, the polluted-prototype proof, and the impact on a real object or flow (not only the
prototype). For CSPP from a URL, note it is a single crafted link that fires for any victim who opens it.
For SSPP, warn that the pollution persists for the Node process lifetime and that confirmation used only
safe probes. Give the fix: block `__proto__` / `constructor` / `prototype` as keys in any user-controlled
property path, use `Object.create(null)` / `Map` for user-keyed data, `Object.freeze(Object.prototype)`
and `--disable-proto=delete` as defence-in-depth, schema-validate JSON, and update vulnerable libraries
(lodash 4.17.11+, jQuery 3.4.0+, Express 4.17.4+). See `references/prevention-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (10 sources, 10 extracted notes) with links.
