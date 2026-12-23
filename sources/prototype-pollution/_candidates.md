# Prototype Pollution - source candidates (Find + Filter, 2026-12-23; autonomous run item 10/10, LAST)

Scope = polluting `Object.prototype` (JS, and the equivalent in other prototype-based runtimes) so that
a property the attacker injects via a special key (`__proto__`, `constructor.prototype`,
`constructor[prototype]`) is inherited by every object, then abused through a **gadget** that reads
that inherited property as if it were trusted config. Two halves:

- **Client-side prototype pollution (CSPP):** pollution source in the browser (URL query/hash parsed
  into an object, `location.hash`, JSON merge, `postMessage`, cookie parser, `$.extend`, deparam,
  querystring libs) -> gadget in a client library or app code (option object read from
  `Object.prototype`) -> **DOM XSS** (script `src`/`innerHTML`/`document.write`/jQuery `html()`/
  template `sanitize`/`$.globalEval`), open redirect, or CSP bypass. Detect with
  `?__proto__[testprop]=test` then read `Object.prototype.testprop`; DOM Invader automates gadget hunt.
- **Server-side prototype pollution (SSPP):** pollution via a JSON body deep-merged/cloned into an
  object (lodash `merge`/`defaultsDeep`/`mergeWith`, `Object.assign` recursive, `_.set`, express body
  parsers, `mongoose`, `AJV`, config loaders) -> gadget in Node core / a dependency that reads an
  inherited property -> **RCE** (child_process `shell`/`NODE_OPTIONS`/`--require`/`env`/`argv0`,
  `.exec` spawn options), privilege escalation (`isAdmin`), reflected property / behavior change,
  DoS (crash, fixed Content-Type), or data exfil. Black-box detection without the DoS (Heyes:
  JSON-spaces technique, charset/ignore-overriding, reflected properties, status-code probes).

Cross-ref: `xss` (CSPP gadget output is DOM XSS; the payload/sink is the xss skill), `nosqli`
(operator-injection via the same JSON-body abuse), `insecure-deserialization` (native-format RCE twin),
`os-command-injection` (child_process sink reached by the SSPP RCE gadget).

## Methodology / authoritative spines (reliably public)
1. PortSwigger Web Security Academy - Prototype pollution (topic + client-side + server-side sections
   + ~15 labs: client-side via URL/JSON/flawed-sanitization/DOM-Invader; server-side privesc, black-box
   detection, RCE, data exfil, flawed-filter bypass, via Express, via a documented gadget).
   https://portswigger.net/web-security/prototype-pollution
2. PortSwigger Research - Gareth Heyes, "Server-side prototype pollution: Black-box detection without
   the DoS" (2023; JSON-spaces technique, charset/parameter-limit/ignore-case oracles, reflected
   properties, status-code oracle, the RCE gadgets, Server-Side Prototype Pollution Scanner Burp ext).
   https://portswigger.net/research/server-side-prototype-pollution
3. Olivier Arteau - "Prototype pollution attack in NodeJS application" (NorthSec 2018, FOUNDATIONAL:
   the technique's origin, `__proto__` via query/JSON/`_.set`, ast gadget).
   https://github.com/HoLyVieR/prototype-pollution-nsec18 (paper PDF in repo)
4. PortSwigger Research / Gareth Heyes - client-side prototype pollution + DOM Invader gadget hunting
   (widespread client-side gadgets; the `src` / `html` / `sanitizer` gadget families).
   https://portswigger.net/research/widespread-prototype-pollution-gadgets
5. HackTricks - Prototype Pollution (client) + NodeJS __proto__ & prototype pollution to RCE
   (child_process gadgets, lodash/merge sinks, Pug/EJS/Handlebars template-engine RCE gadgets, AST).
   https://book.hacktricks.xyz/pentesting-web/deserialization/nodejs-proto-prototype-pollution
6. Snyk - lodash prototype pollution advisories (CVE-2019-10744 defaultsDeep, CVE-2018-3721 /
   CVE-2018-16487 merge/mergeWith/setWith) - the canonical vulnerable-sink corpus.
   https://security.snyk.io/vuln/SNYK-JS-LODASH-450202
7. BlackFan (Sergey Bobrov) - client-side-prototype-pollution (gadgets + sources catalogue:
   libraries, query-string parsers, and the DOM XSS gadgets per library).
   https://github.com/BlackFan/client-side-prototype-pollution

## Real disclosed / CVE anchors (impact)
8. Michael Stepankin (PortSwigger) - Kibana CVE-2019-7609: prototype pollution -> RCE on Kibana
   Timelion (NODE_OPTIONS / child_process via `__proto__` in a canvas/timelion expression).
   https://research.securitylayer.io / Elastic advisory + writeup.
9. s1r1us / posix - "Prototype Pollution to RCE" chains (Blitz.js, various Node apps; the AST-injection
   and require-chain gadgets). https://blog.s1r1us.ninja/research/PP (and posix.pw proto pollution).
10. Intigriti / YesWeHack - prototype pollution for bug hunters (practical hunting walkthrough,
    sources + gadgets, real finds). https://www.intigriti.com (prototype pollution guide)
11. H1 disclosed - prototype pollution reports (e.g. GitHub/npm ecosystem, or a disclosed CSPP->XSS
    bounty) as a real-world anchor if publicly readable.

## Filter decisions
- KEEP 1-9 as the backbone (1 + 2 are the must-haves: the Academy maps every lab; Heyes is the
  definitive black-box SSPP methodology). 3 = origin/foundational. 4 + 7 = client-side gadget corpus.
  5 = RCE gadget cookbook. 6 = vulnerable-sink CVE corpus. 8 = real RCE anchor (Kibana). 9 = RCE chains.
- 10/11 optional backfill if a gap surfaces (hunting walkthrough + a disclosed bounty).
- Target ~8-12 source files covering 15-20+ distinct techniques/gadgets. Quality over quantity.
- Paraphrase, never copy. No paywalled content. em-dash clean per CLAUDE.md.

## Scrape resolution (Scrape step, 2026-12-23)
10 source files covering 15-20+ distinct techniques/gadgets:
- **01** PS Academy topic (sources/sinks/gadgets; URL `__proto__[x]` + JSON.parse sources; transport_url
  script.src gadget; data: URL XSS).
- **02** PS Academy client-side (manual source hunting dot-vs-bracket; DOM Invader; `constructor.
  prototype` bypass; non-recursive `__pro__proto__to__` sanitization bypass; third-party libs).
- **03** PS Academy browser-APIs (fetch() undefined-options `headers[x-username]` -> innerHTML DOM XSS;
  Object.defineProperty `value`/`configurable` descriptor gadget).
- **04** PS Academy server-side (property-reflection detection; status/json-spaces/charset overrides;
  SSPP scanner; filter bypass; RCE via fork `execArgv --eval`, execSync `shell=vim`+`input`,
  NODE_OPTIONS+shell OAST).
- **05** Heyes SSPP black-box research (DoS vs safe probes: parameter-limit/ignore-prefix/allow-dots/
  content-type-utf7/json-spaces/exposed-headers/status/OPTIONS/json-reflection/immutable-prototype/
  OAST; engine fingerprinting; Burp ext).
- **06** Heyes widespread CSPP gadgets (fetch/defineProperty/localStorage; GA `hitCallback`->setTimeout,
  GTM `sequence`->eval + `event_callback`->setTimeout, Adobe DTM `cspNonce`/`trackingServerSecure`).
- **07** Heyes "Node without the filesystem" (`--import=data:text/javascript,...` RCE via fork, Node>=19).
- **08** HackTricks nodejs PP (constructor vector; array/HTML-element pollution; from-class-to-Object.
  prototype walk; read-side `[[Get]]`/`in` lookup bypass = NOT pollution; jQuery CVE-2019-11358, lodash
  CVE-2018-3721/2019-10744; AST RCE Handlebars `type=Program`/Pug `block`; tools).
- Real anchors: **09** Kibana CVE-2019-7609 (Bentkowski; Timelion `label.__proto__` -> spawn env ->
  `NODE_OPTIONS=--require /proc/self/environ` -> RCE, the foundational gadget), **10** Blitz.js
  CVE-2022-23631 (Gerste/Sonar; superjson referentialEqualities source -> pages-manifest require() ->
  CLI spawn() -> argv0+`--require /proc/self/cmdline`+`shell=/proc/self/exe` RCE, unauth).
- NOT separately scraped (coverage saturated): Arteau NSEC18 paper (PDF didn't render; its 3 conditions
  + origin captured via 08 HackTricks + 05 Heyes credits), BlackFan client-side-prototype-pollution repo
  (its gadgets captured via 06 + 08), Intigriti/YesWeHack hunting guides (SSPP detection captured via
  05), Shcherbakov "silent spring" arXiv (sink gadgets captured via 04/05/07). Can backfill if a gap
  surfaces.
- 4 PortSwigger CSPP labs (DOM-XSS-via-CSPP, alternative-vector, flawed-sanitization, third-party-libs,
  browser-APIs) are URL/JSON-source + DOM-XSS-sink -> expected driveable via same-origin fetch/nav in
  the eval harness. SSPP labs need Burp + Collaborator (OAST) for RCE confirmation -> likely harness-
  limited like deser/XXE-OOB (document in evals).
