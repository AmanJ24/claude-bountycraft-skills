# Methodology, tooling, and reporting

## End-to-end methodology
1. **Find** the single endpoint (suffixes, JS hunt, `{__typename}`, method switch) and **fingerprint**
   the engine (`graphw00f`).
2. **Map** the schema: introspection -> full query -> Voyager/InQL; if blocked, bypass (whitespace/newline
   after `__schema`, GET/urlencoded) or recover (suggestions/Clairvoyance, error oracles, passive, JS).
3. **Access control**: argument IDOR; hidden/private fields; parameter smuggling (add sensitive fields);
   authorization traversal (nested relationships); Relay `node(id:)`; Apollo Federation `_service`/
   `_entities`; mutation mass assignment; bulk-extraction tricks (wildcard args, edges/nodes). Diff
   admin-vs-low-priv.
4. **Request shape**: alias batching (rate-limit bypass / brute force), DoS amplifiers (cautiously), CSRF
   (urlencoded/GET), injection pass-through into sinks.
5. **Prove impact** against a second account or a real sink; report.

## Tooling
- **InQL** (Doyensec): introspection, query-template generation, schema discovery without introspection,
  CLI or Burp extension.
- **GraphQL Voyager** / nathanrandal visualizer: turn a schema into a navigable graph.
- **Clairvoyance**: recover schema from field suggestions when introspection is off.
- **GraphQLmap**: interactive exploitation (dumping, injection).
- **graphw00f**: engine fingerprinting. **graphql-cop**: quick audit of common misconfigs.
- **Burp**: Working-with-GraphQL features (set introspection query, save queries to site map, GraphQL
  message editor); Burp Scanner auto-flags endpoints/introspection/suggestions.
- Driving labs needs no Burp: GraphQL is just POST JSON (or urlencoded) to one endpoint, so `curl`/scripts
  reproduce every technique except WebSocket subscriptions.

## Reporting
State the **move** and the **impact** concretely:
- IDOR: "changing `id` from mine to 1337 returned user 1337's email/token" + the request/response.
- Private field: "`getUser(id:1)` returned the administrator's password hash".
- Parameter smuggling: show the query WITH and WITHOUT the sensitive field, and that a low-priv account
  gets it (diff vs admin).
- Mass assignment: show the mutation injecting `role:"Admin"` and the response confirming the role.
- Batching: the single request with N aliases and the `success:true` alias.
- CSRF: the hosted auto-submit PoC, the content type that worked, and the victim-state change.
- DoS: the amplifier used and the response-time/size blow-up (one moderate proof, no real outage).
- Injection: the resolver argument and the sink reached (quote the sibling skill).

Severity in impact terms: broken access control / IDOR / BOLA / BFLA, account takeover, mass data
exposure, authentication-brute-force, CSRF account change, DoS, or injection/RCE. Not "GraphQL
misconfiguration".

## Fixes to recommend
- Enforce authorization at every field/resolver, not only the endpoint or top-level query; apply it across
  nested relationships, `node(id:)`, and federation entities.
- Disable introspection and field suggestions on private APIs; review public schemas for private fields;
  return generic errors (no schema/stack/data leakage).
- Limit query depth, operation/alias count, and request bytes; add query cost analysis and rate limiting
  that counts OPERATIONS, plus timeouts and resource caps (defends DoS and batching).
- Accept only JSON POST with content-type validation and a CSRF token; do not run mutations over GET.
- Validate/parameterize resolver arguments against SQL/NoSQL/OS/SSRF/XSS/path injection.
- Lock down generated schemas (Hasura/PostGraphile) and federation (`_service`/`_entities`); do not treat
  persisted queries/APQ as an authorization boundary.
