# Other engines, ORM/GraphQL, false positives, and reporting

Distilled from notes 06, 08, 09, 10, 11, 14. Paraphrased. MongoDB is the dominant target; everything else is narrower and mostly tested manually.

## Mongoose ODM (Node) - the modern RCE path
`populate({path, match})` applies `match` filters in-process via the `sift` library (NO sandbox). Forwarding `req.query`/`req.body` into it lets a `$where` value MongoDB would reject reach `sift` and execute as JS on the **Node app server** = RCE (not just DB injection).
```js
Post.find().populate({ path: 'author', match: req.query.author });   // vulnerable
```
- CVE-2024-53900 (<8.8.3/7.8.3/6.13.5): top-level `$where` in `match`.
- CVE-2025-23061 (<8.9.5): bypass - `$where` nested under `$or`: `{"$or":[{"$where":"<expr>"}]}`.
Fix: update; build `match` field-by-field from an allowlist; `mongoose.set('sanitizeFilter', true)` wraps nested operators in `$eq` (safety net, NOT default on `findOne`).

## GraphQL + MongoDB
A resolver forwarding a variable into `find()` without runtime type-checking accepts an object despite a `String!` annotation:
```
query($username:String!){ user(username:$username){ id email } }
# variables: {"username":{"$ne":null}}
```
Introspect `__schema{types{fields{name args{name type{name}}}}}` to map resolvers/args, then test each. Fix: translate filter args through an allowlist; never spread untrusted objects into a filter.

## Other databases (narrower surfaces)
- **CouchDB:** Mango mirrors MongoDB operators - `{"selector":{"username":{"$ne":"nobody"},"password":{"$ne":"invalid"}}}`; `$regex` extraction. CVE-2017-12635: Erlang vs JS JSON parsers handled duplicate `roles` keys differently -> a `_users` doc with two `roles` keys validated against the first but stored the second -> non-admin self-grants `_admin`; chained with CVE-2017-12636 (config -> arbitrary executable) = unauth-write-to-RCE.
- **Redis:** RESP is newline-delimited text; injection = CRLF into a concatenated command (`key\r\nSET x y\r\n`). Rarely a direct web param - the real path is **SSRF -> internal Redis via Gopher** smuggling RESP; `EVAL` Lua if exposed (config failure).
- **Cassandra (CQL):** no UNION, no OR, no subqueries, no SLEEP. Break a quoted string `' AND col2='x`; `' ALLOW FILTERING --` to force a scan past partition-key limits; recon `SELECT ... FROM system_schema.tables/columns`. Largely unprecedented in public bug-bounty/CVE data.
- **Elasticsearch:** user text in a Lucene `query_string` query -> field clauses, boolean operators, wildcards injectable.
- **Memcached:** command injection via a malicious key when code shells it.
- **Neo4j (Cypher):** `MATCH`=`SELECT`; exit `CONTAINS toLower('<in>')` with `in') or 1=1 return m.title AS title//` (dump all) or chain `MATCH (s:Credentials) WITH s.password as pwd return pwd as title//` (cross-node exfil; the final `return ... as title` keeps the expected response field).

## Second-order
Stored input used later in a query unsanitized (password reset, profile updates, queued messages). The sink trusts the field because it round-tripped through storage once (notes 05, 08).

## PHP operator-replacement (note 12)
MongoDB's PHP driver accepts `$where` as a valid PHP VARIABLE name; HTTP parameter pollution can define a `$where` variable and inject JS even into a query that takes no user input. Single-quote `$`-operators to stop replacement.

## Common false positives (re-check before reporting)
- Operator that doesn't change the result set; reflected validation error; `$where` disabled (deprecated 8.0 / `javascriptEnabled:false` / migrated to `$expr`); impact scoped to one collection, not the DB.

## Reporting
1. **Detect + classify** - operator object vs syntax break; name the operator (`$ne`/`$where`/`$regex`) and the engine.
2. **Channel** - reflected / boolean / timing / error, and the exact request.
3. **Proof, minimal and safe** - auth bypass as a specific low-value account, or a bounded extraction (one field's first chars), never a full dump or a destructive always-true query. Note what collection/fields were reachable.
4. **Escalation + impact** - auth bypass -> account/admin takeover -> (if reachable) RCE via a server-side-script feature or ODM `sift`; or data exfiltration scope. For reset-token bypass, show ATO.
5. **Remediation** - reject keys starting with `$` using `startsWith('$')` (NOT a regex - the `/^$/` flaw, Rocket.Chat CVE-2021-22910); validate scalar types at the boundary; disable server-side JS / prefer `$expr`; allowlist operators and query-able fields; never forward `req.body`/`req.query` into `populate`/`match`/`filter`; least-privilege DB accounts; generalize DB error messages (kills the error-based channel); keep ODMs/drivers patched (fixes get bypasses).

## Disclosure note
NoSQLi "confirmation" can reach real internal infrastructure (auth bypass into a real account, RCE on a DB/app server). Stay within an authorized, in-scope program; use the smallest proof; never run OS commands or dump real user data outside an explicit engagement.
