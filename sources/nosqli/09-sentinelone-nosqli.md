---
title: "What Is NoSQL Injection? How It Works and How to Prevent It"
author: SentinelOne (Cybersecurity 101)
url: https://www.sentinelone.com/cybersecurity-101/cybersecurity/nosql-injection/
date_scraped: 2026-11-28 (key content captured from Firecrawl search excerpts; full page archived in tool-results)
platform: other
disclosed_report: none
bounty: not stated
vuln_class: nosqli
---

<!-- Captured from Firecrawl search excerpts (full page was 53KB, archived). Candidate #09. CWE/classification, CVEs, real-world, prevention. -->

# SentinelOne: NoSQL Injection

**Classification:** CWE-943; Injection category, OWASP Top 10 (A03:2021, A05:2025). Attackers change queries to MongoDB/Redis/CouchDB by slipping malicious operators or JavaScript into unsanitized input.

## Key takeaways
- **Operator injection is the most common technique.** `{"$ne":"invalid"}` bypasses a login in a single request; blind `$regex` extraction steals passwords and reset tokens one char at a time.
- **Prevention:** enforce scalar types before building queries; reject keys that start with `$`; disable server-side JavaScript; validate input with schemas (Joi, Ajv, Zod); least privilege; pair with runtime monitoring.

## How it works
**Operator injection:** a Node/MongoDB login builds `{username, password}` from the body. Legit: `{"username":"admin","password":"secret"}`. Attack: `{"username":{"$ne":"invalid"},"password":{"$ne":"invalid"}}` returns every account whose username+password != "invalid" -> auth bypass, no brute force.

**JavaScript injection via `$where`:** input into `$where`, `mapReduce`, `$accumulator`, or `$function` is evaluated as server-side JavaScript. A busy-loop payload pins the MongoDB instance (DoS). Arbitrary JS -> can lead to RCE on the DB server.

**Data exfiltration (blind):** probe field existence via `$where`, then extract char-by-char with boolean-based `$regex`: `{"resetToken":{"$regex":"^A"}}` and observe the differential HTTP response.

## CVEs / real-world
- **Mongoose ORM:** CVE-2024-53900 (`$where` exploitable via user-controlled input); CVE-2025-23061 (incomplete fix - `$where` still reachable nested under `$or` in `populate().match`, bypassing server-level protections).
- **Rocket.Chat CVE-2021-22911 (pre-auth admin takeover):** inject MongoDB's `$regex` into the password-reset token parameter, extract the token char-by-char (`{"$regex":"^A"}` + differential responses) -> admin takeover. (Related to the users.list `$where` RCE chain, source 14.)

## Detection
- **Static:** grep for `$where` with user input, aggregation pipelines built from user-controlled filter objects, endpoints accepting raw JSON query objects.
- **Dynamic:** fuzz string `'"`{ ;$Foo} $Foo \xYZ` for syntax-injection points; special chars `' " \ ; { }` for operator-injection points; HTTP Parameter Pollution to inject a `$where` param; boolean true-vs-false differentials for blind injection.
- **Runtime:** app logs containing MongoDB operator syntax (`$where`, `$regex`, `$ne`, `$gt`).

## Prevention (detail)
- **Strip/reject `$`-keys with `key.startsWith('$')`**, NOT a regex (regex has known bypasses, e.g. CVE-2021-22910's `/^$/` flaw).
- **Disable server-side JavaScript** - removes the `$where` attack surface entirely.
- Schema validation (Joi/Ajv/Zod); scalar-type enforcement; least privilege.
