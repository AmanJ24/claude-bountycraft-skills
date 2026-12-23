# GraphQL extracted notes - tag index

## Sub-variant -> notes
- endpoint discovery (/graphql, /api, suffixes, JS hunting, {__typename}, graphw00f): 01, 02, 03, 06, 07
- introspection (full query, Voyager/InQL): 01, 02, 03, 06
- introspection-disabled schema recovery (field suggestions / Clairvoyance, error oracles, passive, JS): 01, 02, 06
- introspection-defense bypass (whitespace/newline after __schema, GET/urlencoded): 01, 03, 05, 06
- unsanitized-argument IDOR (change id/internalId): 01, 02, 05, 06
- private/hidden-field exposure (postPassword, credentials, projection abuse): 01, 05, 06
- field-level authz bypass / PARAMETER SMUGGLING (add a sensitive field): 03, 08, 09
- authorization traversal (reach protected object via nested relationship): 06, 08
- Relay node(id:) / global object id IDOR: 03, 08
- mutation mass assignment (inject role:Admin): 02, 06
- alias-based rate-limit bypass / batching brute force: 01, 02, 03, 05, 07
- GraphQL CSRF (x-www-form-urlencoded / GET executes mutation / no token): 01, 03, 05
- DoS (deep/nested/circular, alias overloading, array batching, directive overloading, field duplication): 03, 04, 07, 08
- injection pass-through (SQLi/NoSQLi/OS/SSRF via resolver args): 04, 06, 07, 08
- downstream sinks via resolver (stored XSS, file upload + path traversal, RCE): 07
- Apollo Federation _service{sdl}/_entities exposure: 03
- persisted queries/APQ not a boundary; multipart Upload-scalar abuse; CSWSH (WebSocket): 03
- empty-string/regex wildcard filter trick + path enumeration (bulk extraction): 06
- excessive/verbose errors (info disclosure): 04, 08
- generated-API / gateway-proxying over-exposure: 08

## Channel / driveability (for eval)
- in-band, POST JSON to single endpoint (introspection, query IDOR, field exposure, batching, hidden endpoint): 01, 05 - fully curl-driveable
- CSRF via exploit server (deliver to victim): 01, 05 - driveable
- Burp-centric visualization/tooling (Voyager/InQL) - optional, not required to drive

## Real-world / tooling
- REAL disclosed: 09 (New Relic licenseKey parameter smuggling, Jon Bottarini). Paywalled-and-skipped real refs noted in _candidates.md (xalgord $12,500 fintech; jpablo13).
- tools: Voyager, InQL, Clairvoyance, GraphQLmap, graphw00f, graphql-cop, Postman, Burp JWT/GraphQL features.

## PortSwigger lab ladder (eval)
- APPRENTICE: Accessing private GraphQL posts
- PRACTITIONER: Accidental exposure of private GraphQL fields; Finding a hidden GraphQL endpoint; Bypassing GraphQL brute-force protections; Performing CSRF exploits over GraphQL
(5 labs total, all in-band driveable; CSRF needs exploit server)
