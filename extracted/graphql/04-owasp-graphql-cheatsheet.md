# Extraction: OWASP GraphQL Cheat Sheet (defense-oriented, maps the attack surface)

- Vuln type / sub-variant: Defensive reference that enumerates the attack classes it defends against: injection, DoS (depth/amount/cost), broken access control (data/query/mutation), batching attacks, insecure configuration (introspection/GraphiQL, excessive errors).
- Target type: Any GraphQL server; guidance is engine-agnostic.
- Recon signal: n/a (defense), but the control list doubles as a test checklist.
- Root cause: GraphQL shifts validation/authz to resolvers and allows resource-amplifying queries; defaults (introspection/suggestions/verbose errors) leak.
- Exploitation-relevant content (inverted controls = tests):
  - Input validation: resolvers must validate/allowlist args; injection prevention (treat resolver args as untrusted -> SQLi/NoSQLi/OS/SSRF pass-through); process validation.
  - DoS prevention: query depth + amount limiting, timeouts, query cost analysis, rate limiting, server-side batching/caching, resource caps. (Absence = DoS via deep/aliased/batched queries.)
  - Access control: enforce authz at general data access, query (fetch), AND mutation (manipulate) layers (field-level). (Gaps = IDOR/BOLA/BFLA/mass assignment.)
  - Batching attacks: mitigate by limiting operations/aliases per request; absence = brute-force/rate-limit bypass.
  - Secure config: disable introspection + GraphiQL in prod; don't return excessive errors (verbose errors leak schema/internals).
- Bypasses used: n/a.
- Impact: injection, DoS, access-control break, info disclosure.
- Bounty: n/a (reference).
- One-line lesson: every OWASP control maps to a test: no depth/cost limit -> DoS; resolver args unvalidated -> injection; authz not per-field/per-mutation -> IDOR/mass assignment; introspection/suggestions/verbose errors on -> schema leak; no per-request operation cap -> batching brute force.
- Prevention: the controls above.
- Source: OWASP Cheat Sheet Series, GraphQL Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
