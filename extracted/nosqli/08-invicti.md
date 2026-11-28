# Invicti: NoSQLi cheat sheet (the multi-engine + CVE reference)

- **Vuln type / sub-variant:** per-engine operator/syntax injection; Mongoose ODM sift-RCE; Redis CRLF/SSRF; CouchDB parser-discrepancy; Cassandra CQL; GraphQL; second-order; HTTP header injection.
- **Target type:** MongoDB (dominant), Redis, CouchDB, Cassandra, Mongoose (Node), GraphQL resolvers, custom headers.
- **Recon signal:** operator object vs string changes behavior; detection = error-based, boolean, time-based, operator engines.
- **Root cause:** input forwarded without scalar-type validation; ODM/aggregation forwarding whole request objects.
- **Exploitation steps:**
  1. MongoDB auth bypass: `$ne:null`/`$gt:""`/`$in:[...]`; recon `$exists`/`$nin`; $regex char/length extraction; `$where` JS (legacy; deprecated 8.0, `javascriptEnabled` toggle; `$expr` not vulnerable); time-based CPU wait-loop.
  2. Mongoose `populate({match:req.query.author})` -> `sift` runs `$where` JS on the NODE process = app-server RCE (CVE-2024-53900; CVE-2025-23061 bypass via `$where` under `$or`).
  3. Redis: CRLF `key\r\nSET ...\r\n` (rarely a direct param) - real path = SSRF->internal Redis via Gopher; `EVAL` Lua if exposed.
  4. CouchDB: Mango `{"selector":{"username":{"$ne":"nobody"},...}}`; CVE-2017-12635 duplicate `roles` key parser discrepancy -> self-grant `_admin` -> (+CVE-2017-12636) RCE.
  5. Cassandra CQL: no UNION/OR/subquery/SLEEP; break quoted string `' AND col2='x`; `' ALLOW FILTERING --`; recon `system_schema.tables/columns`.
  6. GraphQL: `{"username":{"$ne":null}}` through a `String!` var the resolver doesn't runtime-check; introspection maps the surface.
  7. Second-order: `{"token":{"$ne":null}}` in a reset flow (trusted after round-trip).
  8. Header: `X-User: {"$ne":null}`.
- **Bypasses used:** PHP/Express `param[$ne]=` array parsing; `$or` nesting (Mongoose bypass); null-byte truncation.
- **Impact:** auth bypass, data exfil, app-server RCE (Mongoose/sift), DB RCE (CouchDB chain), DoS. CVSS: Mongoose CVE-2024-53900 (9.1), CVE-2025-23061 (9.0).
- **Bounty:** n/a (CVE reference). CWE-943.
- **Lesson / pattern:** "an object where a string was expected is the entire attack class in one sentence." The most severe recent NoSQLi RCE ran through an ODM's own JS eval (sift), not the DB engine. Engines other than MongoDB have narrow surfaces (test manually).
- **Source:**
  - Title: NoSQL injection cheat sheet
  - Author: Zbigniew Banach (Invicti)
  - URL: https://www.invicti.com/blog/web-security/nosql-injection-cheat-sheet
  - Date: 2026-07-10
  - Disclosed report: none
  - Raw file: `sources/nosqli/08-invicti-cheat-sheet.md`
