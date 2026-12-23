# Hacking GraphQL endpoints with introspection, query, mutation, batching attacks

Source URL: https://www.yeswehack.com/learn-bug-bounty/hacking-graphql-endpoints
Author: Alex Brumen (YesWeHack), 2025-04-08
Scraped: 2026-12-24

---

GraphQL is a query language (Facebook, open-sourced 2015) letting clients request exactly the data needed in a single query, avoiding REST over/under-fetching. Its complexity and flexibility create attack surface: attackers can query deeply nested or unexpected fields, run introspection to reveal the whole schema, and run multiple operations in one request to bypass rate limits. Common GraphQL vulnerabilities: information disclosure, business logic errors, IDOR, improper access control. GraphQL is used by X, Shopify, Facebook, so bounties can be generous.

## Finding endpoints
Common paths (Apollo etc.): /v1/explorer, /v1/graphiql, /graph, /graphql, /graphql/console/, /graphql.php, /graphiql, /graphiql.php. A fuller list is in SecLists. Also search JS files for keywords "query", "mutation", "graphql" to reveal unofficial/decommissioned endpoints.

## Abusing introspection
Introspection lets you query the API for schema details (types, fields, queries, mutations), i.e. self-documentation. If enabled, you gain deep knowledge of the API. Full introspection query:
{__schema{queryType{name}mutationType{name}subscriptionType{name}types{...FullType}directives{name description locations args{...InputValue}}}}fragment FullType on __Type{kind name description fields(includeDeprecated:true){name description args{...InputValue}type{...TypeRef}isDeprecated deprecationReason}inputFields{...InputValue}interfaces{...TypeRef}enumValues(includeDeprecated:true){name description isDeprecated deprecationReason}possibleTypes{...TypeRef}}fragment InputValue on __InputValue{name description type{...TypeRef}defaultValue}fragment TypeRef on __Type{kind name ofType{kind name ofType{...nested...}}}
Import the returned schema into GraphQL Voyager to visualize it.

## Introspection disabled? Use field suggestions (fuzzing)
Introspection is sometimes disabled for unauthorized users. But GraphQL's field-suggestion feature (enabled by default) suggests corrections for mistyped fields: query a field with a deliberate typo and GraphQL suggests close matches, leaking schema info. This is intended behavior (not itself a vuln) but invaluable for recon. Use Clairvoyance and GraphQLmap (or Burp Intruder) rather than manual fuzzing.

## Query vulnerabilities (IDOR / access control)
GraphQL has NO built-in access-control system; developers must write custom resolvers, which can introduce IDOR / improper access control. Example: query currentUser(internalId: 1337){role name email token} should only return the current user; changing internalId retrieves another user's data (IDOR). Adding extra fields can extract unintended data, e.g. listPosts(postId:13){title description} extended with a user{username email firstName lastName} object to fetch sensitive info.

## Mutation vulnerabilities (mass assignment)
Mutations modify data, introducing mass-assignment risk. Example registerAccount(nickname,email,password){token{accessToken} user{email nickname role}}. To test mass assignment, add role:"Admin" directly into the mutation input to see if the app improperly accepts and applies it.

## Batching attacks
Batching combines multiple requests/operations into one request. Like a brute-force but in a single request, a batching attack bypasses authentication and rate-limiting by executing many credential tests or queries simultaneously. (Ref: Wallarm GraphQL batching attack.)

## Tools
GraphQL Voyager (visualize schema), InQL (Doyensec; introspection + query templates + schema discovery where introspection is disabled; CLI or Burp extension), Clairvoyance, GraphQLmap.

## Mitigations
Disable introspection in production (or restrict to authorized users); enforce strict authorization on every resolver; use query whitelisting (allow only pre-approved queries); secure error handling (generic errors to users, detailed logs internally).

References: Raz0r "Looting GraphQL Endpoints for Fun and Profit"; PayloadsAllTheThings GraphQL Injection; Jon Bottarini/Detectify "GraphQL abuse: bypass account-level permissions through parameter smuggling"; talks by 0xlupin and Nick Aleks.
