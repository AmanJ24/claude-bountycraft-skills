# Prototype Pollution skill - sources

10 sources (10 extracted notes in `extracted/prototype-pollution/`), synthesized 2026-12-23.
Paraphrased, not copied. Autonomous run item 10/10 (LAST).

## Methodology / authoritative spines
1. **PortSwigger Web Security Academy - Prototype pollution (topic)** (source/sink/gadget model; URL
   `__proto__[x]` + `JSON.parse` sources; the `transport_url` -> `script.src` gadget; data: URL XSS).
   https://portswigger.net/web-security/prototype-pollution
   -> `extracted/prototype-pollution/01-portswigger-academy-topic.md`
2. **PortSwigger Academy - Client-side prototype pollution** (manual source/gadget hunting; DOM Invader;
   `constructor.prototype` vector; non-recursive-strip bypass; third-party libs).
   https://portswigger.net/web-security/prototype-pollution/client-side -> `02-...-client-side.md`
3. **PortSwigger Academy - Prototype pollution via browser APIs** (fetch() undefined-options gadget;
   Object.defineProperty `value`/`configurable` descriptor gadget).
   https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis -> `03-...-browser-apis.md`
4. **PortSwigger Academy - Server-side prototype pollution** (property-reflection detection; status /
   json-spaces / charset overrides; SSPP scanner; filter bypass; RCE via fork `execArgv`, execSync
   `shell=vim`, NODE_OPTIONS+shell OAST).
   https://portswigger.net/web-security/prototype-pollution/server-side -> `04-...-server-side.md`
5. **PortSwigger Research - Gareth Heyes, "Server-side prototype pollution: black-box detection without
   the DoS"** (2023; the definitive safe-detection methodology: DoS vs safe probes, OAST payload, Burp
   extension). https://portswigger.net/research/server-side-prototype-pollution -> `05-...-sspp-blackbox.md`
6. **PortSwigger Research - Gareth Heyes, "Widespread prototype pollution gadgets"** (2022; browser-API
   gadgets + Google Analytics `hitCallback`, Google Tag Manager `sequence`/`event_callback`, Adobe DTM
   `cspNonce`/`trackingServerSecure`). https://portswigger.net/research/widespread-prototype-pollution-gadgets
   -> `06-...-widespread-gadgets.md`
7. **PortSwigger Research - Gareth Heyes, "Exploiting prototype pollution in Node without the
   filesystem"** (2023; `NODE_OPTIONS=--import=data:text/javascript,...` RCE on Node >= 19).
   https://portswigger.net/research/exploiting-prototype-pollution-in-node-without-the-filesystem
   -> `07-...-node-without-filesystem.md`
8. **HackTricks - NodeJS __proto__ & Prototype Pollution** (constructor vector; array/HTML pollution;
   from-class-to-Object.prototype walk; read-side lookup bypass = NOT pollution; jQuery CVE-2019-11358,
   lodash CVE-2018-3721/2019-10744; AST RCE in Handlebars/Pug; tools).
   https://book.hacktricks.xyz/pentesting-web/deserialization/nodejs-proto-prototype-pollution
   -> `08-hacktricks-nodejs-proto-pollution.md`

## Real-world anchors (RCE chains)
9. **Michał Bentkowski (Securitum) - "Exploiting prototype pollution - RCE in Kibana (CVE-2019-7609)"**
   (the foundational PP->RCE gadget: Timelion `label.__proto__.env` -> spawn env ->
   `NODE_OPTIONS=--require /proc/self/environ` + planted env var -> reverse shell).
   https://research.securitum.com/prototype-pollution-rce-kibana-cve-2019-7609/ -> `09-kibana-cve-2019-7609-bentkowski.md`
10. **Paul Gerste / Sonar - "Remote Code Execution via Prototype Pollution in Blitz.js
    (CVE-2022-23631)"** (unauth 3-gadget chain: superjson `referentialEqualities` source -> Next.js
    `pages-manifest.json` `require()` -> CLI `spawn()` -> `argv0` + `--require /proc/self/cmdline` +
    `shell=/proc/self/exe`). https://www.sonarsource.com/blog/blitzjs-prototype-pollution/
    -> `10-blitzjs-cve-2022-23631-sonar.md`

## Notes on coverage
- Client-side (CSPP -> DOM XSS): sources 01, 02, 03, 06, 08 -> refs recognizing-and-sources.md +
  client-side-gadgets-and-dom-xss.md.
- Server-side detection (safe black-box): sources 04, 05 -> ref server-side-detection.md.
- Server-side RCE: sources 04, 05, 07, 08, 09, 10 -> ref server-side-rce-gadgets.md.
- Prevention + the read-side-lookup false positive: sources 05, 08, 10 -> ref prevention-and-reporting.md.
- Cross-referenced skills: `xss` (the DOM XSS payload a CSPP gadget distributes), `insecure-
  deserialization` (native-format RCE twin; superjson is a deser library), `os-command-injection` (the
  child_process sink), `nosqli` (same JSON-body key abuse), `access-control`/`business-logic`
  (`isAdmin` privesc).
- Dropped for redundancy/budget (coverage saturated via the above): Olivier Arteau's NSEC18 paper (PDF
  did not render; its 3 conditions + origin captured via 08 + 05), BlackFan/client-side-prototype-
  pollution repo (its gadgets captured via 06 + 08), Intigriti/YesWeHack SSPP guides (captured via 05),
  Shcherbakov/Balliu/Staicu "silent spring" arXiv (sink gadgets captured via 04/05/07). Backfill if a
  gap surfaces.
