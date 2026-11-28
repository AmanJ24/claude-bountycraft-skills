# NoSQL Injection: candidate writeups (Find + Filter)

Find/Filter done 2026-11-28 (autonomous run, item 1 of 10). Scope: NoSQL injection end to end. Sub-variants to cover:
- **Detect:** syntax injection (fuzz `' " \ ; { } $` + null byte `%00`), operator injection (JSON body `{"$ne":...}` vs URL bracket/dot notation `param[$ne]=x`), boolean differential (true vs false condition), error-based signals.
- **Operator injection:** `$ne`, `$gt`/`$gte`/`$lt`, `$regex`, `$in`/`$nin`, `$exists`, `$or`/`$and` - auth bypass, record-set manipulation, selecting a target account (`{"$regex":"admin.*"}`).
- **Syntax injection / server-side JS:** `$where`, `mapReduce()`, `$function`, `$accumulator` - break out of the clause, run arbitrary JS; boolean oracle (`&& 0` / `&& 1`), time oracle (`sleep(5000)` / busy-loop), error-based exfil (`throw new Error(JSON.stringify(this))`).
- **Blind extraction:** `$regex` char-by-char (passwords, reset tokens), `$where`+`Object.keys(this)[i].match('^.{n}c.*')` field enumeration, boolean-based and time-based.
- **Contexts:** JSON request body, URL params with bracket/dot notation, GraphQL, ORM layer (Mongoose `populate({match})`), PHP operator-replacement (`$where` as a PHP var).
- **Engines:** MongoDB (primary), CouchDB, Redis, Cassandra (brief).
- **Impact:** auth bypass, data exfiltration, DoS (busy-loop pins the instance), RCE (server-side JS).
- **Prevention:** reject keys starting with `$` (startsWith not regex - CVE-2021-22910 bypass), enforce scalar types, schema validation (Joi/Ajv/Zod), disable server-side JS, least privilege.

Scope boundary: classic **SQL injection** is the sibling class, cross-referenced to the `sqli` skill. GraphQL injection and general input-validation cross-referenced. ORM/ODM injection (Mongoose) is a first-class context here.

Target: 15 to 25 kept. (16 selected.) Ask-before->25 rule respected (scrape ~16).

Status: candidate | keep | drop | scraped

## References / methodology (the spine, reliably public)

| #  | Title | Author / Source | URL | Sub-variant | Status |
|----|-------|-----------------|-----|-------------|--------|
| 01 | NoSQL injection (topic + labs, the spine) | PortSwigger Web Security Academy | https://portswigger.net/web-security/nosql-injection | taxonomy, operator vs syntax, detect->exploit | keep |
| 02 | Lab: Detecting NoSQL injection | PortSwigger | https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection | syntax injection in a category filter, boolean differential | keep |
| 03 | Lab: NoSQL operator injection to bypass authentication | PortSwigger | https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication | `$ne`/`$regex` auth bypass, select admin | keep |
| 04 | Lab: NoSQL operator injection to extract unknown fields | PortSwigger | https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-unknown-fields | `$where` field enum + `$regex` token extraction | keep |
| 05 | NoSQLi: A complete guide to exploiting advanced NoSQLi | Intigriti | https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-nosql-injection-nosqli-vulnerabilities | identify fuzz, operator injection, $where time-delay, syntax JS exec | keep |
| 06 | NoSQL injection (pentest guide) | HackTricks | https://hacktricks.wiki/en/pentesting-web/nosql-injection.html | payload arsenal, $where errors/exfil, Mongoose CVEs, bracket notation | keep |
| 07 | NoSQL Injection - Payloads All The Things | swisskyrepo | https://swisskyrepo.github.io/PayloadsAllTheThings/NoSQL%20Injection/ | operator + auth-bypass + blind payload reference | keep |
| 08 | NoSQL Injection Cheat Sheet (MongoDB, Redis, CouchDB) | Invicti | https://www.invicti.com/blog/web-security/nosql-injection-cheat-sheet | per-engine payloads (Redis/CouchDB coverage) | keep |
| 09 | What Is NoSQL Injection? How It Works and How to Prevent It | SentinelOne | https://www.sentinelone.com/cybersecurity-101/cybersecurity/nosql-injection/ | CWE-943, operator/$where/$regex, Mongoose + Rocket.Chat CVEs, prevention | keep |
| 10 | A Pentester's Guide to NoSQL Injection | Aditya (The SecOps Group) | https://secops.group/blog/a-pentesters-guide-to-nosql-injection/ | practical pentest methodology | keep |
| 11 | What is NoSQL Injection? Exploitations & best practices | Vaadata | https://www.vaadata.com/en/blog/what-is-nosql-injection-exploitations-and-security-best-practices/ | detection + exploitation + prevention | candidate (scrape if gap) |
| 12 | Example of NoSQL Injection in MongoDB ($where replacement) | Imperva | https://www.imperva.com/learn/application-security/nosql-injection/ | PHP operator-replacement, $where even without user input | candidate (ref) |
| 13 | ORM Injection (Mongoose where/populate) | HackTricks | https://hacktricks.wiki/en/pentesting-web/orm-injection.html | ORM-layer operator smuggling | candidate (scrape if ORM thin) |

## Disclosed real findings

| #  | Title | Author / Program | URL | Sub-variant | Status |
|----|-------|------------------|-----|-------------|--------|
| 14 | Post-Auth Blind NoSQLi in users.list API leads to RCE | Rocket.Chat / H1 #1130874 | https://hackerone.com/reports/1130874 | `$where` oracle -> field exfil -> RCE chain, disclosed | keep |
| 15 | NoSQL Injection: Exploitation Techniques and Attack Scenarios | Het Patel (InfoSec Write-ups) | https://infosecwriteups.com/nosql-injection-exploitation-techniques-and-attack-scenarios-434ebec61dbd | techniques + scenarios (check paywall) | keep (check paywall) |
| 16 | NoSQL Injection explained (+ vulnerable app) | Iason Tzortzis (Medium) | https://medium.com/@iason.tzortzis/nosql-injection-explained-ea001026d751 | worked example, deployable lab | keep (check paywall) |

## Deferred / cross-reference (not scraped unless a gap surfaces)
- OWASP WSTG "Testing for NoSQL Injection" - standardized procedure (covered by 01/05/10).
- incibe NoSQLi ($or logical injection) - covered by 05/06.
- corewin NoSQLi guide (Redis/CouchDB/Cassandra) - engine breadth covered by 08.
- SANS@MIC / Popo Hack YouTube - lab walkthroughs (not scraped).
- MongoDB injection dataset (PMC academic) - dataset, not methodology.
- Mongoose CVE-2024-53900 / CVE-2025-23061 - captured via 06/09 (ORM-layer $where via populate.match).
- Rocket.Chat CVE-2021-22911 pre-auth $regex token takeover - captured via 09 (SentinelOne real-world section).

## Paywall watch
- #15 (InfoSec Write-ups) and #16 (Medium @user) may be member-only. If walled, DROP from scrape, note here, continue (autonomous run: do NOT block; user can drop into `Manual_downloads/` later).

## Scrape resolution (2026-11-28, autonomous run)
Scraped + written: 12 source files covering ~15 distinct sources (inline as Opus). PortSwigger labs 02/03/04 folded into source 01 (the Academy topic page includes all three lab solutions inline). Full technique + engine coverage.
- Methodology: 01 PortSwigger topic+labs, 05 Intigriti (second-order, real code sinks), 10 secops (multi-engine + tooling), 15 Het Patel (practitioner).
- Payload/reference: 06 HackTricks (arsenal, $func/$lookup, error-based ref, duplicate-key, Elasticsearch/Mongoose/GraphQL), 07 PayloadsAllTheThings, 08 Invicti (the comprehensive multi-engine cheat sheet: Mongo/Redis-CRLF-Gopher/CouchDB-CVE-2017-12635/Cassandra-CQL/Mongoose-sift-RCE/GraphQL/second-order), 12 Imperva (PHP $where operator-replacement).
- CVEs/classification/prevention: 09 SentinelOne (CWE-943, Mongoose+Rocket.Chat CVEs).
- Real disclosed: 14 Rocket.Chat H1 #1130874 (CVE-2021-22910, $where blind oracle -> admin ATO -> webhook RCE; + the flawed `/^$/` sanitizer bypass), 11 Vaadata (CVE-2024-48573 Aquila CMS + Cypher/Neo4j injection).
- Novel advanced: 16 SensePost error-based (throw new Error(JSON.stringify(this)) full-doc exfil + _id paginator + $expr/$toInt).
Deferred (fetch failed / redundant): Iason Tzortzis Medium (#16 candidate - 500 transient error, redundant with 15); incibe/corewin/appsecmaster (overlap); SensePost part 1 (duplicate-key, covered by 06/16); OPSWAT Mongoose deep-dive (CVEs covered by 06/08/09).
