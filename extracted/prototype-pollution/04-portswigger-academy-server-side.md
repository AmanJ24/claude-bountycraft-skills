# Extract: PortSwigger Academy - Server-side prototype pollution

- **Vuln type / sub-variant:** Server-side PP (SSPP) -> privilege escalation, behavior override, RCE; safe black-box detection.
- **Target type:** Node/Express APIs that merge/clone a JSON request body into an object (lodash merge, body-parser, config loaders); update-user endpoints.
- **Recon signal:** A POST/PUT JSON endpoint; an injected `__proto__.foo` appears in the echoed object; a config-change probe (status/json-spaces/charset) visibly alters the response.
- **Root cause:** Recursive merge of request JSON without key sanitization pollutes the persistent server `Object.prototype`.
- **Exploitation steps:**
  1. Detect via reflection: `{"__proto__":{"foo":"bar"}}` -> `foo` appears in the response (for...in iterates inherited props).
  2. Detect without reflection (non-destructive): pollute `status` (obscure 400-599, http-errors), or `json spaces` (indentation change), or `content-type: ...charset=utf-7` (UTF-7 string decodes). Reset to turn off.
  3. Privesc gadget: on update-user, add `__proto__.isAdmin`/`__proto__.roleid` etc. to inherit admin.
  4. RCE: pollute `child_process` options - `fork().execArgv=["--eval=require('child_process').execSync('cmd')"]`, or `execSync` with `shell=vim` + `input=":! cmd\n"`, or `NODE_OPTIONS`+`shell` for an OAST ping.
- **Bypasses used:** `__proto__` filter -> `constructor.prototype`; non-recursive strip obfuscation; `--disable-proto=delete` bypassed via constructor.
- **Impact:** Privilege escalation, RCE, DoS (destructive probes), data exfil.
- **Bounty:** n/a (reference; 5 labs incl. EXPERT exfil).
- **Lesson / pattern:** SSPP is detected by SAFE behavior-change probes (never destructive ones on real targets), then escalated through a child_process options gadget. Pollution persists for the process lifetime, so never break prod.
- **Source:**
  - Title: Server-side prototype pollution
  - Author: PortSwigger
  - URL: https://portswigger.net/web-security/prototype-pollution/server-side
  - Date: living doc (scraped 2026-12-23)
  - Disclosed report: none
  - Raw file: `sources/prototype-pollution/04-portswigger-academy-server-side.md`
