---
title: "Server-side Template Injection in lodash.js (_.template)"
author: zerohex
url: https://hackerone.com/reports/904672
date_published: 2020-06-22 (disclosed 2021-06-28)
date_scraped: 2026-11-28
platform: hackerone
disclosed_report: https://hackerone.com/reports/904672
bounty: hidden (eventually valid; CVE-2021-23337, CVSS High 8.6)
vuln_class: ssti
---

<!-- Raw scraped text below (trimmed). Candidate #23. Library-level SSTI sink: lodash _.template; the ${} ES-template-delimiter eval; the "escapeHTML doesn't help" lesson; the dangerous-sink-grep angle. -->

# lodash `_.template` SSTI (CVE-2021-23337)

**Module:** lodash 4.17.15 (~26.6M weekly downloads). **Sink:** `_.template()`.

**Vuln:** `_.template` does not properly validate user-supplied input. An app that lets an attacker control a value processed by `_.template` can be exploited: inject JS inside `${...}`, which the server evaluates.

**PoC app (the dangerous pattern):**
```js
const _ = require('lodash');
const escapeHTML = require('escape-html');
app.get('/', (req, res) => {
  const name = req.query.name
  const compiled = _.template("Hello " + escapeHTML(name) + ".");  // user input in the TEMPLATE STRING
  res.status(200).send(compiled());
});
```
- `?name=Test${JSON.stringify(process.env)}` -> leaks all env vars.
- `?name=Fred${7*7}` -> `Fred49`.

**Why it works:** lodash's `_.template` interprets `${}` as ES template delimiters by design (regex `reEsTemplate = /\$\{([^\}]*(?:\\.[^\}]*)*)\}/g`). When matched, the content is evaluated as an embedded expression. **`escapeHTML()` does NOT help** - it escapes HTML entities, but `${...}` contains no HTML-special chars, so the template delimiters pass straight through. Escaping is the wrong defense for a template-source sink.

**Disclosure arc (a lesson in itself):** Initially closed **Informative** ("templates should not be built from untrusted input; works as designed"). Later confirmed as a real bug: **CVE-2021-23337** (Command Injection in lodash `template`), CVSS High 8.6. Shows that "works as designed" template sinks are still exploitable vulns when fed untrusted input.

**Generalizable lesson:**
- The SSTI sink can live in a **library/dependency**, not the app's own template engine. Grep dependencies for dangerous sinks: lodash `_.template`, `compile(userInput)`, `render_template_string`, `createTemplate`, `new Template(StringReader(userInput))`, `Velocity.evaluate`.
- User input must be a RENDERING VARIABLE, never part of the template SOURCE string. Concatenating input (even HTML-escaped) into the template source = SSTI.
- Node/JS `${...}` is the delimiter here (not `{{...}}`); probe accordingly.
