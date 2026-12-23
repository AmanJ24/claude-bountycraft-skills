# Extraction: PortSwigger Academy - GraphQL API vulnerabilities (topic)

- Vuln type / sub-variant: The GraphQL attack spine: endpoint discovery, unsanitized-argument IDOR, schema discovery (introspection + suggestions), introspection-defense bypass, alias-based rate-limit bypass, GraphQL CSRF.
- Target type: Any app with a GraphQL API (single endpoint for all operations).
- Recon signal: One endpoint handles all requests. Universal query query{__typename} returns {"data":{"__typename":"query"}} on any GraphQL endpoint. Common paths /graphql, /api, /api/graphql, /graphql/api, /graphql/graphql, try +/v1. Non-GraphQL requests often error "query not present". Try alternate methods (GET, POST x-www-form-urlencoded) if POST JSON fails.
- Root cause: Implementation/design flaws: introspection left on, resolvers that access objects directly by a client-supplied argument without authz, no content-type validation / no CSRF token, rate limiters that count HTTP requests not operations.
- Exploitation steps (per lab):
  1. Unsanitized arguments / IDOR: products query returns only listed items and sequential ids; id 3 missing -> query product(id:3) to fetch the delisted/hidden object. Same pattern reaches other users' data by changing an id argument.
  2. Schema discovery: probe {__schema{queryType{name}}}; run the full introspection query (remove onOperation/onFragment/onField directives if it fails); visualize with a GraphQL visualizer/Voyager. Even hidden fields (postPassword) and credentials get returned if you ask for them.
  3. Suggestions: if introspection is off, Apollo field-suggestion error messages ("Did you mean 'productInformation'?") leak schema; Clairvoyance automates recovery.
  4. Introspection-defense bypass: insert a special char (space/newline/comma, ignored by GraphQL) after __schema to defeat a regex that only blocks "__schema{"; e.g. query{__schema\n{queryType{name}}}. Also try GET or x-www-form-urlencoded, since the defense may only apply to POST.
  5. Alias-based rate-limit bypass: aliases let one request contain many operations of the same field; rate limiters counting HTTP requests are bypassed, enabling brute force / bulk checks in a single request.
  6. GraphQL CSRF: arises when the endpoint does not validate content-type and has no CSRF token; a POST x-www-form-urlencoded (or GET) can be forged cross-site to run a mutation (e.g. changeEmail).
- Bypasses used: introspection regex bypass (whitespace/newline), method switch (GET/urlencoded), alias batching.
- Impact: information disclosure, IDOR, broken access control, privilege escalation, CSRF-driven account changes; severe (admin takeover).
- Bounty: n/a (reference). 5-lab ladder: private posts (APPRENTICE), accidental field exposure, hidden endpoint, brute-force-protection bypass, CSRF (all PRACTITIONER).
- One-line lesson: find the single endpoint, map the schema (introspection/suggestions/bypass), then abuse arguments (IDOR), aliases (rate-limit/DoS), and missing content-type/CSRF checks.
- Prevention: disable introspection + suggestions in private APIs; review public schemas for private fields; limit query depth/operations/bytes + cost analysis; only JSON POST with content-type validation + CSRF token.
- Source: PortSwigger Web Security Academy, GraphQL API vulnerabilities (topic). https://portswigger.net/web-security/graphql
