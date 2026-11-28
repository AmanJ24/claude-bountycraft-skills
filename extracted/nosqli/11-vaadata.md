# Vaadata: NoSQLi (CVE-2024-48573 Aquila CMS + Cypher/Neo4j)

- **Vuln type / sub-variant:** operator injection (auth bypass + ORM reset-token), $where JS extraction, Cypher injection (Neo4j graph DB).
- **Target type:** PHP MongoDB login, Mongoose `findOne` reset flow, Neo4j-backed search (film catalogue).
- **Recon signal:** operator object in param; Cypher `') or 1=1 return ...//` in a search box.
- **Root cause:** direct insertion of user data into engine queries; `sanitizeFilter` not applied to `findOne` by default.
- **Exploitation steps:**
  1. MongoDB auth bypass: `db.users.find({email:{$ne:"x"},password:{$ne:"y"}})`.
  2. CVE-2024-48573 (Aquila CMS): `Users.findOne({resetPassToken:token})` with no check -> inject `{$ne:...}` in token -> reset ANY account's password unauth.
  3. $where extraction: `(this.password.match('^a.*'))` char-by-char.
  4. Cypher (Neo4j): exit `CONTAINS toLower('...')` with `test') or 1=1 return m.title AS title//` -> dump all; `test') MATCH (s:Credentials) WITH s.password as pwd return pwd as title//` -> dump passwords (final `return pwd as title` keeps the expected response field).
- **Bypasses used:** `//` comment to drop trailing Cypher; `$ne` where `sanitizeFilter` is absent.
- **Impact:** auth bypass, unauth account takeover (reset-token), char-by-char data exfil, Neo4j full-node + cross-node extraction.
- **Bounty:** n/a (CVE-2024-48573 disclosed).
- **Lesson / pattern:** NoSQLi spans graph DBs too (Cypher injection = same principle, different payload: `MATCH`=`SELECT`, exit condition + always-true + chain a query). ORM safety nets (`sanitizeFilter`) must be EXPLICITLY applied (not default on `findOne`). NoSQLi exfil is often limited to one collection (less than SQLi).
- **Source:**
  - Title: What is NoSQL Injection? Exploitations and Security Best Practices
  - Author: Julien Bracon & Amin Traore (Vaadata)
  - URL: https://www.vaadata.com/en/blog/what-is-nosql-injection-exploitations-and-security-best-practices/
  - Date: 2025-03-25
  - Disclosed report: none (CVE-2024-48573)
  - Raw file: `sources/nosqli/11-vaadata-nosqli.md`
