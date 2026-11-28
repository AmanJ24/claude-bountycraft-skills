# Sources: NoSQL Injection skill

12 source files (covering ~15 distinct sources) distilled into `extracted/nosqli/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/nosqli/`. Paraphrased, never copied; only citation lines overlap source text. Source 01 (PortSwigger topic) includes the three NoSQLi lab solutions inline, so labs 02/03/04 are folded into it.

Scope: NoSQL injection end to end (syntax vs operator injection, auth bypass, data extraction via boolean/time/$regex/error channels, `$where`/`$function`/`$func` server-side JS and escalation to RCE, second-order, Mongoose ORM + GraphQL, other engines CouchDB/Redis/Cassandra/Elasticsearch/Memcached/Neo4j-Cypher, prevention). Classic SQL injection is a separate class, cross-referenced to the `sqli` skill.

## References and methodology (no single finding)

| # | Title | Author | URL | Role |
|---|-------|--------|-----|------|
| 01 | NoSQL injection (topic + labs: detection, bypass-auth, extract-unknown-fields) | PortSwigger Web Security Academy | https://portswigger.net/web-security/nosql-injection | spine: syntax vs operator, detect->exploit, $where/$regex extraction, timing |
| 05 | NoSQLi: a complete guide to exploiting advanced NoSQLi | blackbird-eu (Intigriti) | https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-nosql-injection-nosqli-vulnerabilities | SQLi-vs-NoSQLi contrast, real code sinks, time-delay exfil, second-order |
| 06 | NoSQL injection (pentest guide) | carlospolop / HackTricks | https://hacktricks.wiki/en/pentesting-web/nosql-injection.html | payload arsenal, $func/$lookup, error-based ref, duplicate-key, Elasticsearch/Mongoose/GraphQL |
| 07 | NoSQL Injection (payload reference) | swisskyrepo / PayloadsAllTheThings | https://swisskyrepo.github.io/PayloadsAllTheThings/NoSQL%20Injection/ | operator + auth-bypass + blind payloads |
| 08 | NoSQL injection cheat sheet (MongoDB/Redis/CouchDB/Cassandra/Mongoose/GraphQL) | Zbigniew Banach (Invicti) | https://www.invicti.com/blog/web-security/nosql-injection-cheat-sheet | the comprehensive multi-engine + CVE reference |
| 09 | What Is NoSQL Injection? How It Works and How to Prevent It | SentinelOne | https://www.sentinelone.com/cybersecurity-101/cybersecurity/nosql-injection/ | CWE-943, Mongoose + Rocket.Chat CVEs, prevention |
| 10 | A Pentester's Guide to NoSQL Injection | Aditya / The SecOps Group | https://secops.group/blog/a-pentesters-guide-to-nosql-injection/ | multi-engine (Mongo/Elasticsearch/Redis/Memcached/CouchDB) + tooling |
| 12 | NoSQL Injection ($where PHP operator-replacement) | Imperva | https://www.imperva.com/learn/application-security/nosql-injection/ | PHP `$where` variable injection via HPP |
| 16 | NoSQL error-based injection | Reino Mostert (SensePost) | https://sensepost.com/blog/2025/nosql-error-based-injection/ | novel fast full-document exfil (throw/Error, $toInt, _id paginator) |

## Disclosed / real-world findings

| # | Title | Author / Program | URL | Disclosed report | Outcome |
|---|-------|------------------|-----|------------------|---------|
| 14 | Post-Auth Blind NoSQLi in users.list leads to RCE | SonarSource / Rocket.Chat | https://hackerone.com/reports/1130874 | yes | CVE-2021-22910, High 8.8; $where blind oracle -> admin ATO -> webhook RCE; `/^$/` sanitizer bypass |
| 11 | What is NoSQL Injection? (incl. CVE-2024-48573 Aquila CMS + Cypher/Neo4j) | Julien Bracon & Amin Traore (Vaadata) | https://www.vaadata.com/en/blog/what-is-nosql-injection-exploitations-and-security-best-practices/ | CVE-2024-48573 disclosed | reset-token $ne bypass (unauth ATO); Cypher injection |
| 15 | NoSQL Injection: Exploitation Techniques and Attack Scenarios | Het Patel (InfoSec Write-ups) | https://infosecwriteups.com/nosql-injection-exploitation-techniques-and-attack-scenarios-434ebec61dbd | none | practitioner writeup applying the methodology |

## CVEs referenced across sources
CVE-2021-22910 / CVE-2021-22911 (Rocket.Chat), CVE-2024-53900 / CVE-2025-23061 (Mongoose `populate.match`/sift), CVE-2017-12635 / CVE-2017-12636 (CouchDB parser discrepancy -> RCE), CVE-2024-48573 (Aquila CMS reset-token), CVE-2023-28359 (Rocket.Chat Meteor listEmojiCustom).

## Extracted notes
Each source has a structured note in `extracted/nosqli/NN-*.md` (tags + CVE index in `extracted/nosqli/_tags.md`). Candidate list, filter rationale, and scrape-resolution in `sources/nosqli/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
OWASP WSTG "Testing for NoSQL Injection" (covered by 01/05/10), incibe/corewin/appsecmaster (overlap), SensePost part 1 "getting rid of pre/post conditions" (duplicate-key, covered by 06/16), OPSWAT Mongoose CVE deep-dive (covered by 06/08/09), Iason Tzortzis Medium (fetch 500'd; redundant with 15).
