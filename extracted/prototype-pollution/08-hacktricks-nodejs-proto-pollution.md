# Extract: HackTricks - NodeJS __proto__ & Prototype Pollution

- **Vuln type / sub-variant:** PP cookbook - vectors, array/HTML pollution, AST template-engine RCE, CVE gadgets, and the read-side lookup-bypass look-alike.
- **Target type:** Node apps using recursive merge / path-assign / clone; template engines (Handlebars, Pug); jQuery `$.extend`; lodash; object-backed security dictionaries.
- **Recon signal:** `({}).isAdmin` becomes truthy after injection; a template renders attacker code; a bracket-key dictionary returns truthy for `__proto__`/`toString`.
- **Root cause:** Arteau's 3 conditions - recursive merge, property-definition-by-path, object cloning.
- **Exploitation steps:**
  1. Vectors: `__proto__`, `constructor.prototype`, override functions (`__proto__.toString`); walk from a specific object to Object.prototype via `.constructor.prototype`.
  2. Array pollution: `a.constructor.prototype[1]="yolo"` fills unwritten index 1 of other arrays.
  3. HTML pollution: `settings[root][ownerDocument][body][innerHTML]="<svg onload=alert(document.domain)>"`.
  4. AST RCE Handlebars: pollute `type="Program"` + `body=[MustacheStatement{NumberLiteral value: require('child_process').execSync('id')}]` -> compiler treats input as pre-parsed AST -> code exec. Pug: pollute `__proto__.block` with a Text node containing the command.
- **Bypasses used:** `constructor.prototype` when `__proto__` is blocked; AST injection circumvents template sanitization.
- **Impact:** DOM XSS (client), RCE (server template engines), privilege escalation, auth/OTP bypass (read-side lookup).
- **Bounty:** n/a (reference; cites CVE-2019-11358 jQuery, CVE-2018-3721/2019-10744 lodash, CVE-2019-7609 Kibana).
- **Lesson / pattern:** TWO distinct bug shapes share the `__proto__` key: (1) real pollution (WRITE to the prototype), and (2) read-side `[[Get]]`/`in` lookup bypass (NOTHING written - a bracket-key dictionary with a truthiness check returns truthy for inherited `__proto__`/`toString`/`constructor`; fix = `Object.hasOwn`/`Map`). Template engines are a prime server RCE sink via AST injection.
- **Source:**
  - Title: NodeJS - __proto__ & Prototype Pollution
  - Author: HackTricks (carlospolop et al.)
  - URL: https://book.hacktricks.xyz/pentesting-web/deserialization/nodejs-proto-prototype-pollution
  - Date: living doc (scraped 2026-12-23)
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/08-hacktricks-nodejs-proto-pollution.md`
