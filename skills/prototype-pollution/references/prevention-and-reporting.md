# Prototype pollution: prevention, false positives, and reporting

## Prevention (give these in the report)
- **Block the dangerous keys** in any user-controlled property path or merge:
  `__proto__`, `constructor`, `prototype`. Blocking only `__proto__` is insufficient (the
  `constructor.prototype` vector survives), and the strip must be recursive (defeat `__pro__proto__to__`).
  This is the generalizable fix the Blitz.js maintainers applied.
- **Use null-prototype objects** for any object built from user-controlled keys: `Object.create(null)`
  or `{__proto__:null}`. Such an object inherits nothing, so a `__proto__` key is just data and there is
  no prototype to reach.
- **Use `Map`/`Set`** for user-keyed dictionaries (lookup tables, session stores, authz maps, OTP
  stores). They do not inherit from `Object.prototype`, which also kills the read-side lookup bypass.
- **Schema-validate JSON** input (allowlist expected keys) before merging it anywhere.
- **Avoid unsafe recursive merge / clone / path-assign** of untrusted data; if unavoidable, use a
  library version that sanitizes keys.
- **Defence-in-depth:** `Object.freeze(Object.prototype)` as early as possible (some old libs break);
  Node `--disable-proto=delete` (still block `constructor.prototype`).
- **Update vulnerable libraries:** lodash >= 4.17.11 (CVE-2018-3721) / >= 4.17.12 (CVE-2019-10744),
  jQuery >= 3.4.0 (CVE-2019-11358), Express >= 4.17.4, superjson >= 1.8.1 (CVE-2022-23631), and patch
  any CSPP gadget in shipped libraries/analytics even if no source is known (defence-in-depth).
- **Harden the read side too:** use `Object.hasOwn(obj, key)` (not `key in obj`, `Reflect.has`,
  `obj[key] !== undefined`, or `obj.hasOwnProperty` which breaks on null-proto objects).

## Common false positives (do not over-report)
- **Read-side prototype-chain lookup bypass** - a bracket-key dictionary with a truthiness check returns
  truthy for inherited `__proto__`/`toString`/`constructor`. Nothing is written to any prototype, so it
  is NOT prototype pollution; it is an insecure object-as-map lookup (still a real bug: auth/OTP bypass).
  Report it as such, with the `Object.hasOwn`/`Map` fix.
- **Pollution with no gadget** - the prototype is polluted but no code reads the injected property into
  a sink. Document it as a latent issue; it is not yet exploitable.
- **Own property shadows the gadget** / **null-prototype object** - the injected prototype property is
  never used. No impact.
- **Client reflection without a sink** - `?__proto__[x]=y` pollutes but nothing reaches HTML/JS
  execution. No XSS.
- **An irreversible/DoS probe fired** - if a server-side probe (`encoding`, `expect`) stuck or crashed
  the app, you demonstrated DoS, not a clean detection; prefer reversible probes.

## Reporting checklist
1. **Source** - the exact parameter / JSON key / path and the merge/clone/path-assign that accepts
   `__proto__` (or `constructor.prototype`). Include the raw request or URL.
2. **Confirmation** - CSPP: a console screenshot of `Object.prototype.<prop>`. SSPP: a reversible
   behavior-change probe (JSON-spaces indentation, obscure status code) or an OAST interaction; state
   explicitly that you used only non-destructive probes.
3. **Gadget + sink + impact** - name the undefined property the app reads and what it reaches:
   - CSPP -> DOM XSS: show the executing payload (e.g. `?__proto__[transport_url]=data:,alert(1);//`)
     and that it is a single crafted link firing for any victim who opens it.
   - SSPP -> privilege escalation: show the authz flip (`isAdmin`/`roleid`).
   - SSPP -> RCE: show the child-process chain (env / NODE_OPTIONS / --require|--import) and the OAST or
     command proof; note the chain generalizes (Kibana/Blitz pattern).
4. **Persistence / blast radius** - for SSPP, warn that the pollution lasts the Node process lifetime
   and affects all users/requests; for CSPP from a URL, that it is a zero-interaction link.
5. **Fix** - the key-blocking + null-prototype/Map guidance above, plus the specific library upgrade.
6. **Cleanup** - client-side clears on refresh; server-side cannot be reset without a restart, so you
   confirmed only on a lab/owned target and did not leave a shared prototype polluted or run a
   destructive payload in production.
