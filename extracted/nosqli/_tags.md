# NoSQLi extracted notes: tag index (normalized)

12 notes covering ~15 distinct sources (01 = PortSwigger topic + 3 labs).

## By injection type
- **Operator injection (auth bypass):** 01, 05, 06, 07, 08, 09, 10, 11, 14, 15
- **Syntax injection (break the query):** 01, 06, 10, 15
- **Server-side JS ($where/$function):** 01, 05, 06, 08, 10, 11, 12, 14, 16
- **Blind - boolean:** 01, 06, 08, 10, 14, 15
- **Blind - time-based ($where sleep/busy-loop):** 01, 05, 07, 08
- **Blind - $regex char-by-char:** 01, 06, 08, 09, 10, 14
- **$where Object.keys field enumeration:** 01, 15
- **Error-based (throw/Error, $toInt):** 06, 16
- **Second-order / stored:** 05, 08
- **Duplicate-key / last-wins:** 06, 16
- **PHP operator-replacement (HPP $where var):** 12
- **Null-byte truncation:** 01, 06, 15, 16

## By operator
- `$ne` / `$gt` / `$in` / `$nin` / `$exists` (auth bypass + recon): 01, 05, 06, 07, 08, 09, 11
- `$regex` (extraction): 01, 06, 08, 09, 10, 14
- `$where` (JS): 01, 05, 06, 08, 10, 12, 14, 16
- `$lookup` (cross-collection, aggregate): 06
- `$func` (RCE, MongoLite/Cockpit): 06
- `$expr` / `$function` / `$toInt`: 08, 16

## By engine
- **MongoDB (primary):** 01, 05, 06, 07, 08, 09, 10, 11, 12, 14, 15, 16
- **CouchDB (Mango + CVE-2017-12635/12636):** 08, 10
- **Redis (CRLF/RESP/Gopher-SSRF/EVAL):** 08, 10
- **Cassandra (CQL/ALLOW FILTERING):** 08
- **Elasticsearch (Lucene query_string):** 06, 10
- **Memcached (command injection):** 10
- **Neo4j (Cypher injection):** 11
- **Mongoose ODM (sift RCE, populate.match):** 06, 08, 09
- **GraphQL (resolver filter forwarding):** 06, 08

## By context
- **JSON request body:** 01, 05, 06, 07, 08, 09, 14, 15
- **URL / bracket notation (`param[$ne]=`):** 01, 06, 07, 08, 10
- **HTTP header:** 08
- **Password-reset token flow:** 05, 08, 09, 11, 14
- **ORM layer (Mongoose):** 06, 08, 09

## By impact
- **Auth bypass:** 01, 05, 06, 07, 08, 09, 10, 11, 14, 15
- **Data extraction / exfil:** 01, 06, 08, 09, 10, 11, 14, 16
- **RCE:** 06 ($func), 08 (Mongoose sift / CouchDB chain), 09, 14 (webhook)
- **DoS:** 01, 09, 10 (busy-loop / FLUSHALL)
- **Account takeover (reset-token):** 05, 11, 14

## By source type
- **Methodology spine:** 01, 05, 10, 15
- **Payload / multi-engine reference:** 06, 07, 08, 12
- **Classification / CVEs / prevention:** 09
- **Disclosed real-world:** 14 (Rocket.Chat RCE), 11 (Aquila CMS CVE-2024-48573)
- **Novel research:** 16 (error-based)

## CVEs captured
CVE-2021-22910 / CVE-2021-22911 (Rocket.Chat), CVE-2024-53900 / CVE-2025-23061 (Mongoose), CVE-2017-12635 / CVE-2017-12636 (CouchDB), CVE-2024-48573 (Aquila CMS), CVE-2023-28359 (Rocket.Chat Meteor).
