# Imperva: NoSQLi ($where PHP operator-replacement)

- **Vuln type / sub-variant:** $where JavaScript injection; PHP `$where` variable/operator-replacement via HTTP parameter pollution.
- **Target type:** PHP MongoDB apps, even queries with no user input.
- **Recon signal:** contaminated HTTP params create a `$where` PHP variable -> MongoDB errors (invalid query) even without the literal `$where` string.
- **Root cause:** MongoDB's PHP driver accepts `$where` as a valid PHP variable NAME; an attacker creates a `$where` variable to inject JS. `$`-operators not single-quoted get replaced by a PHP variable value.
- **Exploitation steps:**
  1. Data manipulation: control the data `$where` receives -> inject JS evaluated in the query.
  2. Operator replacement: pollute HTTP params to define a `$where` variable -> `$where: function() { //arbitrary JavaScript }` runs even on a query with no user input.
- **Bypasses used:** HTTP parameter pollution to inject a PHP `$where` variable.
- **Impact:** server-side JS execution, data extraction/manipulation.
- **Bounty:** n/a.
- **Lesson / pattern:** PHP's variable/operator-replacement quirk makes `$where` injectable via HPP even where the query itself takes no user input. Mitigation: single-quote `$`-operators; validate; disable server-side JS.
- **Source:**
  - Title: NoSQL Injection (MongoDB $where operator replacement)
  - Author: Imperva
  - URL: https://www.imperva.com/learn/application-security/nosql-injection/
  - Date: n/a
  - Disclosed report: none
  - Raw file: `sources/nosqli/12-imperva-nosqli.md`
