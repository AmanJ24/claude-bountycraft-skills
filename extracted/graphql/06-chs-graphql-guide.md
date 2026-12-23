# Extraction: chs.us - GraphQL security testing tutorial (introspection to authz)

- Vuln type / sub-variant: Step-by-step methodology with extraction tricks and an authz testing recipe: discovery/fingerprinting, introspection + blocker bypass, schema recovery without introspection, query/data extraction tricks, mutations/mass-assignment, authorization flaws (BOLA/BFLA/IDOR), injection through GraphQL.
- Target type: Any GraphQL engine (fingerprint first).
- Recon signal: common endpoints + JS hunting + universal probe + engine fingerprinting (graphw00f).
- Exploitation steps / distinct tricks:
  - Schema recovery w/o introspection: field suggestions, ERROR ORACLES (malformed queries whose errors leak types/fields), passive capture (observe app traffic), source/JS review.
  - Data extraction tricks: primitive vs object fields; by-argument fetch; EMPTY-STRING / REGEX WILDCARD trick (pass "" or a wildcard to a filter arg to dump all records); Relay edges/nodes traversal; PROJECTION ABUSE (request fields you shouldn't see); PATH ENUMERATION (walk nested object relationships to reach sensitive data).
  - Mutations & mass assignment: inject privileged input fields.
  - Authorization flaws recipe: enumerate objects, try IDs you don't own (BOLA), try operations your role shouldn't run (BFLA), authentication bypass via GraphQL (an unauthenticated query path that should be gated).
  - Injection: resolver args flow into SQL/NoSQL/OS/etc.
- Bypasses used: introspection blockers (whitespace/newline); error oracles; wildcard filter args.
- Impact: schema disclosure, bulk data extraction, IDOR/BOLA/BFLA, mass assignment, injection.
- Bounty: n/a (reference, with CVE context).
- One-line lesson: even with introspection off you can recover the schema (suggestions, error oracles, JS), and extraction tricks like empty-string/wildcard args and path enumeration turn one query into a full data dump; test authz at object AND function level.
- Prevention: field-level authz, disable introspection/suggestions, validate args, limit filters.
- Source: chs.us, GraphQL Security Testing Tutorial. https://chs.us/guides/graphql/
