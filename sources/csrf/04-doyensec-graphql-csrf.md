# Doyensec - That single GraphQL issue that you keep missing (GraphQL CSRF)
Source: https://blog.doyensec.com/2021/05/20/graphql-csrf.html
Authors: Tomasz Swiadek, Andrea Brancaleoni | 2021-05-20
Scraped: 2026-11-29

## Why GraphQL is wrongly believed CSRF-safe
GraphQL endpoints "typically accept Content-Type application/json only", which is widely believed
invulnerable to CSRF (JSON triggers CORS preflight; "JSON can't be made from urlencoded"). BOTH
assumptions are often false because middleware translates incoming requests from other formats
(query params, `application/x-www-form-urlencoded`, `multipart/form-data`). This false sense of
security means devs often skip CSRF protection -> easy attack surface.

## POST-based GraphQL CSRF
A valid query normally sent as application/json:
```
POST /graphql    content-type: application/json
{"operationName":null,"variables":{},"query":"{ user { firstName __typename } }"}
```
is often ALSO accepted as form-urlencoded:
```
POST /graphql    Content-Type: application/x-www-form-urlencoded
query=%7B%0A++user+%7B%0A++++firstName%0A++++__typename%0A++%7D%0A%7D%0A
```
which Burp "Generate CSRF PoC" turns into an auto-submit form with a hidden `query` input. Because
GraphQL resolvers are decoupled from the app layer, ANY query - including **mutations** - can be
issued this way.

## GET-based GraphQL CSRF
Two common issues:
1. **GET accepted for queries AND mutations.** A misconfigured exposed **GraphiQL console** (dev-only
   tool) lets an attacker's page issue arbitrary query/mutation via GET (GraphiQL allows mutations
   via GET). Unlike classic CSRF (a few endpoints), GraphQL CSRF is system-wide (all operations).
   PoC: an `<iframe src="https://graphql.victim.com/?query=mutation%20AddFile(...)...">`.
2. **State-changing operation misplaced as a `query`** (queries are meant to be non-state-changing;
   most servers block mutations over GET, but a state-changing *query* slips through). Enumerate
   query names (tool: InQL) to find them. Example: a `SetUserEmail($email)` query with a guessable
   `id` -> GET-based CSRF PoC via iframe changing the victim's email.

## CSRF-protection bypass in the wild
Devs sometimes explicitly disable protection, e.g. graphene-django:
`url(r'^graphql', csrf_exempt(GraphQLView.as_view(graphiql=True)))`.

## XS-Search via GraphQL GET CSRF
A GET-CSRF-able GraphQL endpoint enables XS-Search: force the victim to make a query the attacker
can't make, infer success/failure from RESPONSE TIMING (binary search). Example:
`isEmailAvailable(email:"foo@bar.com")` as a GET -> enumerate private-platform users by timing.

## Research numbers
~30 top GraphQL endpoints, 2 days: ~50% vulnerable to some XS-Search (GET-based CSRF), ~10% to CSRF.

## Prevention
Framework built-in CSRF protection; origin verification; double-submit cookies; user-interaction;
do NOT use GET for state changes; extend CSRF protection to GET too. SameSite=Lax default helps the
common vectors but is not complete.
```
