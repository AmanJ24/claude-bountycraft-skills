# PortSwigger Labs: GraphQL API Vulnerabilities Writeup (ALL LABS)

Source URL: https://medium.com/@awes0me.writes/portswigger-labs-graphql-api-vulnerabilities-writeup-all-labs-a47f1a7d12cf
Author: awes0meness (Medium), 2025-11-04 (isAccessibleForFree: true)
Scraped: 2026-12-24

---

Walkthrough of all five PortSwigger GraphQL labs. Valuable for eval mapping; shows the exact query/endpoint tricks.

## Lab I - Accessing private GraphQL posts (APPRENTICE)
A hidden blog post has a secret password. GraphQL queries retrieve posts via POST /graphql/v1 and responses carry an id; post id 3 is missing from the list. Set an introspection query -> the Blogpost type has a postPassword field. Then call getBlogPost with id 3 and request postPassword. Returns the password (e.g. 93g4j01uzzg3w91j4o1cwpuplnw5ovo5); submit to solve.

## Lab II - Accidental exposure of private GraphQL fields (APPRENTICE)
User management is GraphQL. Login hits a /graphql endpoint. Use InQL to introspect; find a getUser query that takes an Int! id. In Repeater set id to 1 -> returns the administrator's credentials (e.g. administrator:g0e5dw0hk1mz7ov2bgx7) because the query exposes credential fields without auth. Login as admin, delete carlos.

## Lab III - Finding a hidden GraphQL endpoint (PRACTITIONER)
No GraphQL endpoint visible in traffic. Probe common suffixes; all return "Not Found" except /api which returns "Query not present". Confirm with /api?query=query{__typename} (GraphQL confirmed). An introspection query is blocked ("introspection is not allowed"). BYPASS: the server excludes queries matching the regex "__schema{" (with the brace), so insert a newline character (%0a) after __schema (i.e. __schema%0a{...}) and the full introspection returns. Then use getUser to find carlos's id (3) and a deleteUser/deleteOrganizationUser mutation with id 3 to delete carlos.

## Lab IV - Bypassing GraphQL brute-force protections (PRACTITIONER)
Login is a GraphQL mutation with a rate limiter per origin. BYPASS via alias-based batching: one request containing many aliased login mutations (bruteforce0..N), each trying a different password for username carlos, e.g.
  bruteforce$index:login(input:{password:"$password", username:"carlos"}){ token success }
Build the aliases from the authentication-labs password list (a JS snippet in Burp's console copies the query). Send once; find the alias whose response has success:true (e.g. bruteforce25 -> carlos:superman). Login to solve. The rate limiter counts requests, not operations inside one request, so a single batched request slips past it.

## Lab V - Performing CSRF exploits over GraphQL (PRACTITIONER)
The GraphQL endpoint accepts Content-Type x-www-form-urlencoded, so it is CSRF-able (no CSRF token, and the simple-request content type avoids preflight). Steps: the changeEmail mutation normally posts JSON; change the request method to POST with Content-Type application/x-www-form-urlencoded and a url-encoded body:
  query=<url-encoded changeEmail mutation>&operationName=changeEmail&variables={"input":{"email":"hacker@hacker.com"}}
Generate a CSRF PoC (auto-submitting form), host on the exploit server, deliver to victim -> changes the victim's email.

Key takeaways: introspection and field-suggestion leak the schema; private fields (postPassword, credentials) get exposed by querying them; hidden endpoints found by probing /api etc. and confirmed with {__typename}; introspection defenses that regex-match "__schema{" are bypassed by a newline; alias batching defeats per-request rate limits; a form-urlencoded-accepting GraphQL endpoint is CSRF-able.
