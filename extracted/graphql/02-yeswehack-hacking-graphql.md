# Extraction: YesWeHack - Hacking GraphQL endpoints

- Vuln type / sub-variant: Practical attack guide: introspection, suggestion-fuzzing, query IDOR / extra-field extraction, mutation mass-assignment, batching.
- Target type: GraphQL endpoints in mobile/SaaS/ecommerce (high-value programs: X, Shopify, Facebook).
- Recon signal: Endpoint paths /v1/explorer, /graphiql, /graph, /graphql, /graphql/console, /graphql.php; SecLists has a full list; search JS files for "query"/"mutation"/"graphql" to find unofficial/decommissioned endpoints.
- Root cause: No built-in access control; developers hand-write resolvers; introspection/suggestions leak schema; one request can carry many operations.
- Exploitation steps:
  - Introspection: full __schema query -> import into GraphQL Voyager.
  - Suggestions fuzz: when introspection is off, a deliberate typo makes GraphQL suggest close field names (enabled by default); use Clairvoyance/GraphQLmap.
  - Query IDOR: currentUser(internalId:1337){role name email token}; change internalId to read another user. Add extra objects/fields (user{username email firstName lastName}) to a reachable query to extract more.
  - Mutation mass-assignment: registerAccount(...){user{role}} -> add role:"Admin" to the input to see if the app applies it.
  - Batching: combine many operations into one request to brute-force / bypass auth and rate limits.
- Bypasses used: suggestion fuzzing (introspection-off), batching (rate-limit/auth).
- Impact: information disclosure, IDOR, mass-assignment privesc, auth/rate-limit bypass.
- Bounty: notes GraphQL bounties can be generous (big-company adoption).
- One-line lesson: map the schema (introspection or suggestions), then hit resolvers with changed id arguments (IDOR), extra fields (over-fetch), injected privileged input (mass assignment), and batched operations (brute force).
- Tools: GraphQL Voyager, InQL (Doyensec), Clairvoyance, GraphQLmap.
- Prevention: disable introspection in prod; strict authz on every resolver; query whitelisting; generic errors.
- Source: YesWeHack (Alex Brumen), Hacking GraphQL endpoints. https://www.yeswehack.com/learn-bug-bounty/hacking-graphql-endpoints
