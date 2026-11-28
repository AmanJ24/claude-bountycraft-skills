# SentinelOne: NoSQLi classification, CVEs, prevention

- **Vuln type / sub-variant:** operator injection (most common), $where JS (DoS/RCE), blind $regex extraction.
- **Target type:** Node/MongoDB login, Mongoose ODM, password-reset flows.
- **Recon signal:** fuzz `'"`{ ;$Foo}` for syntax; `' " \ ; { }` for operator; HPP to inject `$where`; boolean differentials.
- **Root cause:** unsanitized input as operators/JS; CWE-943; OWASP A03:2021 / A05:2025.
- **Exploitation steps:**
  1. Operator auth bypass: `{"username":{"$ne":"invalid"},"password":{"$ne":"invalid"}}` (one request).
  2. $where JS: busy-loop -> DoS; arbitrary JS -> RCE on DB server.
  3. Blind exfil: probe field via $where, extract with `{"resetToken":{"$regex":"^A"}}` differentials.
- **Bypasses used:** HTTP Parameter Pollution to inject `$where`; regex-sanitizer flaw (`/^$/`).
- **Impact:** auth bypass, DoS, RCE, token/password exfil.
- **Bounty:** n/a (CVE reference).
- **Lesson / pattern:** CVEs - Mongoose CVE-2024-53900 / CVE-2025-23061 (`$where` via `populate.match`, bypass under `$or`); Rocket.Chat CVE-2021-22911 (pre-auth `$regex` reset-token takeover). Prevention: reject `$`-keys with `key.startsWith('$')` NOT regex (CVE-2021-22910 flaw); disable server-side JS; schema validation (Joi/Ajv/Zod); scalar enforcement; least privilege.
- **Source:**
  - Title: What Is NoSQL Injection? How It Works and How to Prevent It
  - Author: SentinelOne
  - URL: https://www.sentinelone.com/cybersecurity-101/cybersecurity/nosql-injection/
  - Date: n/a
  - Disclosed report: none
  - Raw file: `sources/nosqli/09-sentinelone-nosqli.md`
