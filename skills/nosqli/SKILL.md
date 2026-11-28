---
name: nosqli
description: Use when user input may reach a NoSQL query (MongoDB and friends) either as query SYNTAX or as a value whose TYPE isn't checked: a login/search/lookup/filter/password-reset field, a JSON body, a URL param that might be an array (`param[$ne]=x`), a GraphQL variable, an HTTP header, or a Mongoose/ODM filter. Covers detecting NoSQLi and distinguishing syntax injection from operator injection, authentication bypass with operators (`$ne`/`$gt`/`$in`/`$regex`), data extraction (boolean/time/$regex char-by-char, `$where`+`Object.keys` field enumeration, and fast error-based full-document exfil), server-side JavaScript execution via `$where`/`$function`/`$func` and escalation to RCE, second-order and ORM-layer (Mongoose `populate.match`/sift) and GraphQL injection, other engines (CouchDB, Redis, Cassandra/CQL, Elasticsearch, Neo4j/Cypher), false positives, and reporting. Research/methodology only: it does not send requests to live targets.
---

# NoSQL Injection (NoSQLi)

Synthesized from ~15 real writeups and references (the PortSwigger NoSQL topic + its labs, the Intigriti and SecOps guides, the HackTricks and Invicti payload references, PayloadsAllTheThings, SentinelOne, Vaadata, SensePost's error-based research, and disclosed findings: Rocket.Chat's `$where` blind-oracle RCE chain (CVE-2021-22910), Mongoose's `populate.match` sift RCE (CVE-2024-53900/CVE-2025-23061), CouchDB's parser-discrepancy chain (CVE-2017-12635/12636), and Aquila CMS's reset-token bypass (CVE-2024-48573)). Every pattern traces to `sources.md`. Disclosed impact ran from auth bypass to full RCE.

**The one idea:** NoSQLi happens wherever user input reaches a query in a way the app didn't intend, and it comes in two shapes. **(1) Operator injection** - you supply an *object/operator* (`{"$ne":null}`) where the app expected a *scalar string*; the query's logic changes (auth bypass, record selection, char-by-char extraction) with no quote-breaking at all. **(2) Syntax injection** - you *break the query text* (or land in a `$where` clause) and inject your own condition or JavaScript. The single clearest tell is **an object where a string was expected**. Decide which shape you have, then: operator -> bypass/extract with `$ne`/`$gt`/`$in`/`$regex`; syntax -> break out, run JS (`$where`), and read back through a boolean, timing, or error channel.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Real testing needs an authorized, in-scope program and accounts/data you control. "Confirming" NoSQLi can mean bypassing a real login, dumping real user tokens, or running JavaScript on production infrastructure; an always-true condition reused in an UPDATE/DELETE can destroy data. Prove it with the smallest safe payload, extract a minimal proof, and never dump real users' data or run commands outside an explicitly authorized engagement (see `../../CLAUDE.md`).

**Scope boundary:** this skill is NoSQL injection. Classic **SQL injection** is the sibling class, cross-referenced to the `sqli` skill (same "where does input land / how is the result revealed" spine, different query languages). GraphQL and general input-validation are cross-referenced. Server-side JavaScript injection outside a DB (`eval`/`vm`) is adjacent.

## 1. Recognize it

NoSQLi is the input that changes query *logic* without necessarily breaking any quotes. The first tells: an operator object (`{"$ne":"x"}`) that changes the result set, a fuzz string that errors or changes behavior, a `$where`-style boolean/timing difference, or a leaked MongoDB error.

Detection probes (notes 01, 05, 06, 08, 09):
- **Syntax fuzz** any input: `'"`{ ;$Foo} $Foo \xYZ` (URL-encode; JSON-escape in a JSON context). An error or changed response = syntax possibly interpreted. A single `'` that breaks the query but `'\''` that doesn't = injectable.
- **Operator probe**: replace a string value with an operator object - JSON `{"field":{"$ne":"invalid"}}`, or URL/bracket `field[$ne]=invalid`. Behavior change vs a plain string = input forwarded without type checking.
- **Boolean differential**: `' && 0 && 'x` vs `' && 1 && 'x` (syntax), or a known-true vs known-false condition (operator). Different responses = a server-side query is affected.

## 2. Where it hides

Any input that reaches a NoSQL query, especially where the app trusts a value's type. Full catalog in `references/detection-and-contexts.md`.
- **Login / auth** (the classic): `{"username":{"$ne":null},"password":{"$ne":null}}`.
- **Password-reset / token verification**: `{"token":{"$ne":null}}` (second-order and real CVEs live here, notes 05, 11, 14).
- **Search / category / filter** params (syntax injection, note 01).
- **Any JSON body field**; **URL params that parse as arrays** (`param[$ne]=` in PHP/Express `qs`); **GraphQL variables** a resolver doesn't runtime-type-check; **HTTP headers** read into a query; **ODM filters** (Mongoose `populate({match})`).

## 3. Test methodology

Detect -> classify (syntax vs operator) -> exploit, then fingerprint the engine.

1. **Detect** - syntax fuzz + operator probe + boolean differential (§1). In a JSON API, also try GET->POST with `Content-Type: application/json`; in a form app, try bracket notation.
2. **Operator injection** (notes 01, 05, 07, 08): auth bypass `{"$ne":null}` / `{"$gt":""}`; target an account `{"$in":["admin","administrator"]}` or `{"$regex":"admin.*"}`; recon with `$exists`/`$nin`; extract data char-by-char with `$regex` (`{"password":{"$regex":"^a.*"}}`).
3. **Syntax / server-side JS** (notes 01, 05, 06, 16): break out and inject a condition (`'||'1'=='1`) or JavaScript via `$where`; read back through a **boolean** (`this.password[0]=='a'`), **timing** (`sleep(5000)` / CPU busy-loop), or **error** channel. Enumerate unknown fields with `Object.keys(this)[i].match('^.{n}c.*')`. Full payloads in `references/operator-injection.md` and `references/server-side-js-and-syntax.md`.
4. **Extract** - the fastest channel wins: error-based `throw new Error(JSON.stringify(this))` dumps whole documents incl. unknown fields when the app leaks DB errors (note 16); otherwise boolean/time/$regex char-by-char. See `references/blind-and-extraction.md`.
5. **Escalate** - server-side JS -> RCE (`$func`, Mongoose `sift`, or an app feature that runs scripts like a webhook); map the engine (CouchDB/Redis/Cassandra/Neo4j each differ). See `references/engines-orm-and-reporting.md`.

## 4. Known bypass / evasion patterns

Summary; full list in the references.
- **Delivery form:** JSON nested object `{"$ne":null}` <-> URL bracket `field[$ne]=` (PHP/Express parse `param[$ne]=x` as an object) <-> form-data parameter arrays. If one input is filtered, move to another (JSON body, header, GraphQL var).
- **Kill trailing conditions:** JS truthy + comment/null-byte - `'||'1'=='1`, `'||1||'x`, `'||1==1//`, `'||1==1%00`, or a trailing `fizzy'%00` (MongoDB may ignore chars after a null).
- **Sanitizer bypass:** operator-key filters written as regex are buggy (`/^$/` matches end-of-string, not a literal `$`, so `$where` survives - Rocket.Chat CVE-2021-22910); use `startsWith('$')`. ORM safety nets (`sanitizeFilter`) are off by default on `findOne`. Mongoose's `$where` top-level block was bypassed by nesting under `$or` (CVE-2025-23061). Duplicate-key last-wins overrides earlier constraints on string-built filters.
- **Where JS is disabled:** `$expr`+`$toInt` error-based still leaks values; `$regex` operator extraction needs no JS at all.

## 5. Common false positives

- **An operator that doesn't change the result set** isn't injection - confirm a real behavior difference (true vs false condition), not just "no error."
- **A reflected fuzz string / validation error** can be input validation, not query interpretation. Confirm the condition reaches the query (boolean differential).
- **`$where` may be disabled** (deprecated since MongoDB 8.0, `javascriptEnabled:false`, or migrated to `$expr` which doesn't run JS) - treat `$where` JS as a legacy avenue to test, not assume. Fall back to operator/`$regex`.
- **Impact is often one collection**, not the whole DB (unlike SQLi) - don't overclaim; scope what the injected query can actually reach (notes 11, 08).
- **CSTI/template `{{...}}`** or SSJI in `eval`/`vm` is a different class - NoSQLi is specifically the database query.

## 6. Reporting

Lead with proven impact, smallest safe PoC first. Full guidance in `references/engines-orm-and-reporting.md`.
- Show the **detect + classify** step (operator object vs syntax break) and the **channel** (reflected result, boolean, timing, or error) you used.
- Prove with the least-damaging payload: an auth bypass as a specific low-value account, or a bounded extraction (one field's first chars), not a full dump or a destructive always-true condition.
- State the **escalation**: auth bypass -> account/admin takeover -> (if reachable) RCE via a server-side-script feature; or data exfiltration of what fields/collection. Name the engine + operator so triage can reproduce.
- Note the fix precisely (reject `$`-keys with `startsWith`, scalar-type validation, disable server-side JS / prefer `$expr`, allowlist operators/fields, never forward request objects into `populate`/filters).

## 7. Sources

See `sources.md` for the full list (~15 writeups/references, with the extracted-note links).
