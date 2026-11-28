# SecOps: Pentester's Guide to NoSQLi (multi-engine + tooling)

- **Vuln type / sub-variant:** per-engine injection - MongoDB verb injection, Elasticsearch, Redis, Memcached, CouchDB; command/object/JS injection.
- **Target type:** login forms, search fields, key-value lookups across 5 engines.
- **Recon signal:** understand each engine's syntax; inject + observe; engine-specific special chars.
- **Root cause:** unsanitized input in engine-specific queries/commands.
- **Exploitation steps:**
  1. MongoDB: `{username:{$gt:""}}` matches all; `{username:"secops",password:{$ne:null}}` auth bypass.
  2. Elasticsearch: inject an OR-style clause so the query matches ALL docs.
  3. Redis: append a command via RESP newline (e.g. `SET` then `FLUSHALL`/`DEL`).
  4. Memcached: command injection via a malicious key (`'; system("rm -rf /"); #`) in code that shells the key.
  5. CouchDB: special chars in `db.get(...)` alter the query -> unauthorized access.
  6. Blind: JS `' || '1'=='1` always-true; `$regex` char-by-char brute (Burp Intruder, differential content length e.g. 343 vs 263).
- **Bypasses used:** engine-specific special chars; always-true tautology.
- **Impact:** auth bypass, data exfil, arbitrary command execution (Memcached), DB deletion.
- **Bounty:** n/a (Vulnmachines practice labs).
- **Lesson / pattern:** NoSQLi is a FAMILY - each engine has its own protocol/query language and its own injection surface. Tooling: NoSQLMap (MongoDB/Cassandra/CouchDB; boolean/error/time; `--sql-shell`), NoSQL-Exploitation-Framework.
- **Source:**
  - Title: A Pentester's Guide to NoSQL Injection
  - Author: Aditya / The SecOps Group
  - URL: https://secops.group/blog/a-pentesters-guide-to-nosql-injection/
  - Date: 2023-04-14
  - Disclosed report: none
  - Raw file: `sources/nosqli/10-secops-pentester-guide.md`
