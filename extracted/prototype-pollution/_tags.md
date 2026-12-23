# Prototype Pollution - normalized tags across extracted notes

## Sources (how the prototype gets polluted)
- `source-url-query` - `?__proto__[x]=y` / `?__proto__.x=y` in query string (01, 02)
- `source-url-fragment` - same via `#` hash (02)
- `source-json-parse` - `JSON.parse('{"__proto__":{...}}')` then merge; `__proto__` becomes an own key (01, 05)
- `source-web-message` - postMessage JSON (01)
- `source-recursive-merge` - lodash merge/defaultsDeep, `$.extend(true,...)`, Object.assign-deep (05, 08)
- `source-path-assign` - `obj[a][b]=c` / superjson referentialEqualities / `_.set` (08, 10)
- `source-object-clone` - deep clone routines (08)

## Vectors / bypasses (reaching the prototype + defeating defenses)
- `vector-__proto__` - the classic accessor (01, 02)
- `vector-constructor-prototype` - `constructor[prototype][x]` when `__proto__` is blocked (02, 04, 08)
- `bypass-nonrecursive-strip` - `__pro__proto__to__` collapses to `__proto__` after one strip (02, 04)
- `bypass-dot-vs-bracket` - try both notations (02)
- `bypass-disable-proto` - `--disable-proto=delete` defeated via constructor (04, 05)
- `block-keys-fix` - block `__proto__`/`constructor`/`prototype` in any user property path (10, 08)

## Client-side sinks / gadgets (CSPP -> DOM XSS)
- `gadget-script-src` - config `transport_url`/`trackingServerSecure` -> `script.src` (01, 06)
- `gadget-innerHTML` - `cspNonce`/`bodyHiddenStyle`/fetch `x-username` -> innerHTML (03, 06)
- `gadget-fetch-options` - undefined `headers`/`body` of `fetch()` (03, 06)
- `gadget-defineProperty-value` - descriptor without `value`/`configurable` (03, 06)
- `gadget-eval` - GTM `sequence` -> eval (06)
- `gadget-setTimeout` - GA `hitCallback` / GTM `event_callback` -> setTimeout (06)
- `gadget-localstorage` - `Object.prototype.foo` read via `localStorage.foo` getter (06)
- `gadget-html-element` - overwrite `ownerDocument.body.innerHTML` (08)
- `gadget-array-index` - pollute unwritten array indexes (08)
- `tool-dom-invader` - Burp auto source+gadget+PoC finder (02, 06)

## Server-side detection (SSPP black-box, Node/Express)
- `detect-property-reflection` - injected `__proto__.foo` echoed via for...in (04, 05)
- `detect-status-override` - http-errors `status` 400-599 flip (04, 05)
- `detect-json-spaces` - Express `json spaces` indentation (safe, reversible) (04, 05)
- `detect-charset-utf7` - body-parser `content-type` charset=utf-7 decode (04, 05)
- `detect-parameter-limit` / `detect-ignore-query-prefix` / `detect-allow-dots` - qs options (05)
- `detect-exposed-headers` - CORS `exposedHeaders` reflected (05)
- `detect-options-head` - OPTIONS Allow omits HEAD (05)
- `detect-json-reflection` - `__proto__` vs `__proto__x`; Lodash excluded-property (05)
- `detect-immutable-prototype` - `({}).__proto__.__proto__={}` throws vs `="x"` no-op (05)
- `detect-oast` - async DNS via NODE_OPTIONS `--inspect` payload (safe + exploitable) (04, 05)
- `dos-destructive-probe` - `encoding`/`expect`/Object.keys/body-overwrite (own targets only) (05)
- `tool-sspp-scanner` - portswigger + doyensec Burp extensions (05, 08)

## Server-side impact / RCE gadgets
- `impact-privesc` - `isAdmin`/`roleid` on update-user (04, 08)
- `rce-fork-execArgv` - `child_process.fork().execArgv=["--eval=..."]` (04)
- `rce-execSync-shell-input` - `shell=vim` + `input=":! cmd\n"` (04)
- `rce-node-options-require-environ` - `NODE_OPTIONS=--require /proc/self/environ` + planted env var (09)
- `rce-node-options-require-cmdline` - `--require /proc/self/cmdline` + `argv0` + `shell=/proc/self/exe` (10)
- `rce-node-options-import-data` - `--import=data:text/javascript,...` (Node>=19, no file) (07)
- `rce-ast-template-engine` - Handlebars `type=Program`/Pug `block` AST injection (08)
- `impact-dos` - crash via destructive pollution (05)
- `impact-behavior-override` - config/flag change (01, 04)

## Look-alikes / false positives (NOT prototype pollution)
- `readside-lookup-bypass` - bracket-key dictionary + truthiness check returns truthy for inherited `__proto__`/`toString`/`constructor`; NOTHING written; fix `Object.hasOwn`/`Map` (08)
- `standalone-no-gadget` - prototype polluted but no sink reads the property = inert (01)
- `own-property-shadows` - gadget defined as an own property; polluted prototype ignored (01)

## Prevention
`Object.create(null)` / `{__proto__:null}`, `Map`/`Set` for user-keyed data, block the 3 key names,
`Object.freeze(Object.prototype)`, `--disable-proto=delete` (defence-in-depth), schema-validate JSON,
update libs (lodash 4.17.11+, jQuery 3.4.0+, Express 4.17.4+). (01, 04, 05, 08, 10)

## Cross-skill pointers
- `xss` (CSPP gadget output is DOM XSS; the payload/sink detail lives there)
- `insecure-deserialization` (native-format RCE twin; superjson is a deser library)
- `os-command-injection` (child_process sink the SSPP RCE gadget reaches)
- `nosqli` (same JSON-body operator/key abuse surface)
- `access-control` / `business-logic` (privesc via `isAdmin` pollution)

## Real-world anchors
Kibana CVE-2019-7609 (Timelion -> spawn env -> NODE_OPTIONS=--require /proc/self/environ RCE);
Blitz.js CVE-2022-23631 (superjson referentialEqualities -> pages-manifest require -> CLI spawn ->
argv0+/proc/self/cmdline+/proc/self/exe RCE, unauth); jQuery CVE-2019-11358; lodash CVE-2018-3721 /
CVE-2019-10744; GA/GTM/Adobe-DTM CSPP gadgets exploited on real game/WordPress sites.
