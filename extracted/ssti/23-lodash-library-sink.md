# lodash `_.template` SSTI (library sink, CVE-2021-23337)

- **Vuln type / sub-variant:** library-level SSTI sink (Node.js); `${}` ES-template-delimiter evaluation -> code injection.
- **Target type:** any app passing attacker-controlled input into lodash `_.template()` as part of the template STRING.
- **Recon signal:** `?name=Fred${7*7}` -> `Fred49`; `${JSON.stringify(process.env)}` -> env dump.
- **Root cause:** `_.template` interprets `${...}` as ES template delimiters (regex `reEsTemplate`) and evaluates the content as an embedded expression; input concatenated into the template source.
- **Exploitation steps:**
  1. Identify the sink (dependency grep: `_.template`, `compile(userInput)`).
  2. Inject `${expr}` into the controlled value.
  3. `${JSON.stringify(process.env)}` secret dump; escalate to command injection (CVE-2021-23337).
- **Bypasses used:** `escape-html` does NOT help - `${...}` has no HTML-special chars, so HTML-escaping passes it through.
- **Impact:** secret disclosure -> command injection (CVSS High 8.6). Initially closed "Informative / works as designed", later confirmed as CVE-2021-23337.
- **Bounty:** hidden.
- **Lesson / pattern:** the SSTI sink can live in a dependency, not the app's own engine; user input must be a rendering VARIABLE, never part of the template SOURCE; HTML-escaping is the wrong defense for a template sink; Node/JS delimiter is `${...}`. "Works as designed" template sinks are still real vulns.
- **Source:**
  - Title: Server-side Template Injection in lodash.js (_.template)
  - Author: zerohex
  - URL: https://hackerone.com/reports/904672
  - Date: 2020-06-22 (disclosed 2021-06-28)
  - Disclosed report: https://hackerone.com/reports/904672 (CVE-2021-23337)
  - Raw file: `sources/ssti/23-h1-lodash-template-sink.md`
