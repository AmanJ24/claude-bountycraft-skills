# Extraction: WunderGraph - The 13 most common GraphQL vulnerabilities

- Vuln type / sub-variant: A 13-item taxonomy that frames GraphQL security as parse/normalize/validate plus authz/DoS/injection/config. Items: (1) parsing operations vs URLs, (2) normalization can leak fields, (3) operation validation minefield, (4) DoS attacks, (5) SQL injection, (6) authentication vulns, (7) AUTHORIZATION TRAVERSAL attack, (8) Relay global object identification, (9) gateway/proxying vulns, (10) introspection, (11) generated APIs, (12) CSRF, (13) excessive errors.
- Target type: GraphQL servers, generated APIs (Hasura/PostGraphile-style), federated gateways/routers.
- Recon signal: generated APIs expose broad schemas; routers/gateways may trust upstream; normalization behaviour differs per engine.
- Root cause: the engine does a lot implicitly (parse/normalize/validate), and auto-generated or gateway-fronted schemas expose more than intended; authz must traverse nested relationships.
- Exploitation-relevant items:
  - (4) DoS: deeply nested/aliased/batched queries exhaust resources (no depth/cost limit).
  - (5) SQL injection: resolver passes an argument into a query unsafely.
  - (7) Authorization traversal: reach a protected object by traversing a relationship from an object you ARE allowed (nested field authz gap) - the generalized "parameter smuggling" / path-based authz bug.
  - (8) Relay global object id: node(id:) exposes objects by opaque global id that may decode to a guessable type:id, enabling IDOR.
  - (9) Gateway/proxying: a gateway that forwards subgraph queries may expose internal subgraphs/entities or trust headers.
  - (10)/(11) introspection + generated-API over-exposure: auto-generated CRUD exposes fields/mutations devs never meant to publish.
  - (13) excessive errors: verbose errors leak schema/stack/data.
- Bypasses used: normalization field leak; Relay global-id decoding.
- Impact: DoS, SQLi, authz traversal/IDOR, internal subgraph exposure, info disclosure, CSRF.
- Bounty: n/a (reference/vendor guide).
- One-line lesson: generated and federated GraphQL expand the attack surface - test authorization across NESTED relationships (traversal), decode Relay node ids, probe gateway/subgraph exposure, and remember normalization/generated CRUD can surface fields the UI never shows.
- Prevention: depth/cost limits, parameterized resolvers, per-relationship authz, restrict generated schemas, lock down federation, generic errors.
- Source: WunderGraph, The complete GraphQL Security Guide (13 most common vulnerabilities). https://wundergraph.com/blog/the_complete_graphql_security_guide...
