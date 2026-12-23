# Extraction: HackTricks - GraphQL API Security Testing (full catalogue)

- Vuln type / sub-variant: Widest catalogue incl. advanced/modern vectors beyond the PortSwigger ladder: fingerprint + universal queries, introspection + bypass, querying/searching/mutations, directive overloading, batching brute-force, schema recovery without introspection (error-based reconstruction + engine fingerprinting, InQL v6.1+), CSRF (incl. GET-executes-mutations), multipart Upload-scalar abuse, cross-site WebSocket hijacking (CSWSH), authorization bypass (Relay node(id:) vs direct query), Apollo Federation subgraph exposure (_service{sdl}, _entities), persisted queries/APQ not a security boundary, DoS (alias overloading, array batching, directive overloading, field duplication).
- Target type: GraphQL over POST/GET/WebSocket; Apollo, Relay, federated gateways.
- Recon signal: graphw00f engine fingerprint; universal {__typename}; /graphql suffix brute force; error messages reconstruct schema.
- Root cause: schema/field exposure + per-field authz gaps + resource amplification + missing content-type/origin checks.
- Exploitation steps (distinct additions):
  - Directive overloading / alias overloading / field duplication / array batching: amplify one request into huge server work (DoS) or many operations (brute force).
  - Relay node(id:) bypass: an object blocked on a direct query may be reachable via the global node(id:) interface; compare both.
  - Apollo Federation: query _service{sdl} to dump the subgraph schema, and _entities to fetch entities directly (often unauthenticated).
  - Persisted queries/APQ: treated as a boundary but are not; you can often still send arbitrary ops.
  - CSWSH: GraphQL subscriptions over WebSocket with no origin check -> hijack.
  - Multipart Upload scalar: abuse the file-upload mutation path.
  - CSRF: check whether GET executes mutations.
- Bypasses used: introspection whitespace/newline bypass; WebSocket transport; Relay node(id:); federation entrypoints.
- Impact: info disclosure, IDOR/authz bypass, DoS, CSRF, file-upload abuse, subgraph schema dump.
- Bounty: n/a (reference); notes modern CVEs/engine behaviours.
- One-line lesson: beyond the basics, test transport variants (GET/WS), Relay node(id:), Apollo Federation _service/_entities, persisted-query bypass, and the four DoS amplifiers (alias/array-batch/directive/field-duplication).
- Prevention: depth/complexity limits, disable federation introspection, origin check on WS, validate Upload.
- Source: HackTricks, GraphQL API Security Testing. https://hacktricks.wiki/en/pentesting-web/graphql.html
