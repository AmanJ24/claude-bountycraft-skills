---
title: "NoSQL Injection (MongoDB $where operator replacement)"
author: Imperva (Learn AppSec)
url: https://www.imperva.com/learn/application-security/nosql-injection/
date_scraped: 2026-11-28 (key content from Firecrawl search excerpt)
platform: other
disclosed_report: none
bounty: not stated
vuln_class: nosqli
---

<!-- Captured from the Firecrawl search excerpt. Candidate #12. The distinct PHP "$where operator replacement" angle. -->

# Imperva: NoSQL Injection ($where operator replacement)

## Example #1: Manipulating input data
If the attacker can manipulate the data the `$where` operator receives, they inject malicious JavaScript that MongoDB evaluates as part of the query:
```
db.myCollection.find( { active: true, $where: function() { return obj.credits - obj.debits < $userInput; } } );
```

## Example #2: Replacing the $where operator (PHP variable injection)
If MongoDB parameterizes or discards the query input, attackers use an alternative: NoSQL instances have reserved variable names independent of the app's language. `$where` is a reserved MongoDB query operator that must be passed unchanged (changing it induces DB errors). BUT MongoDB (PHP driver) also accepts `$where` as a valid NAME for a PHP variable -> an attacker creates a PHP variable called `$where` to inject code into the query. (The PHP MongoDB docs warn about this; enclose special `$`-operators in single quotes to stop PHP replacing `$exists` etc. with a variable value.)

This technique works EVEN for queries that don't require user input:
```
db.myCollection.find( { $where: function() { return obj.credits - obj.debits < 0; } } );
```
An attacker assigns data to a PHP variable by contaminating HTTP parameters (parameter pollution). Contaminated params create `$where` variables and can trigger MongoDB errors (invalid query) - the presence of a `$where` value alone exposes the vulnerability even without the literal `$where` string. Full exploit:
```
$where: function() { // inserted arbitrary JavaScript }
```

## Lesson
PHP's operator/variable-replacement quirk makes `$where` injectable via HTTP parameter pollution even on queries with no user input in them. Enclose `$`-prefixed operators in single quotes; validate/sanitize; disable server-side JS.
