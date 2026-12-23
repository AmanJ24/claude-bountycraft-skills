# Recognizing and discovering GraphQL endpoints

## The shape
GraphQL uses ONE endpoint for every operation. A request is usually POST with
`Content-Type: application/json` and a body like `{"query":"...","variables":{...},"operationName":"..."}`.
Operations are `query` (read), `mutation` (write), `subscription` (realtime, often over WebSocket).

## Universal query (confirm an endpoint)
`query{__typename}` returns `{"data":{"__typename":"query"}}` on any GraphQL endpoint (every endpoint has
the reserved `__typename` field). Use it to confirm a candidate URL is GraphQL. A non-GraphQL request to a
GraphQL endpoint often returns "Query not present" / "must provide query string", which is itself a tell.

## Finding the endpoint
Probe common suffixes with the universal query:
`/graphql`, `/api`, `/api/graphql`, `/graphql/api`, `/graphql/graphql`, `/graphql/v1`, `/v1/graphql`,
`/graphiql`, `/v1/explorer`, `/graphql/console`, `/graphql.php`, `/graphiql.php`, `/index.php?graphql`
(SecLists has a full list). Then hunt JS bundles for the strings `query`, `mutation`, `graphql`,
`__typename`, `operationName` to find unofficial/decommissioned endpoints the UI no longer calls.

## Method switching
Best practice is to accept ONLY `application/json` POST (CSRF defense). If POST JSON to the common paths
fails, resend the universal query as:
- a `GET` with `?query=query%7B__typename%7D`
- a `POST` with `Content-Type: application/x-www-form-urlencoded` and `query=...`
If one of these works where JSON POST did not, you have both found the endpoint AND a likely CSRF surface
(and sometimes an introspection-defense bypass, since the defense may only apply to one method).

## Engine fingerprinting
`graphw00f` identifies the engine (Apollo, graphql-ruby, Hasura, Yoga, Sangria, Ariadne, etc.) from
behavioural quirks. The engine tells you defaults: Apollo has field suggestions; some engines enable
introspection by default; generated stacks (Hasura/PostGraphile) expose broad CRUD. Burp Scanner (Pro)
also auto-detects GraphQL endpoints, introspection, and suggestions.

## First-look tells of a bug
- Responses carry sequential ids with a gap (a hidden/delisted object you can query directly).
- A returned object has more fields than the UI displays (private fields reachable).
- Login / password reset / OTP is a mutation (alias-batching brute-force target).
- The endpoint answers GET or `x-www-form-urlencoded` (CSRF).
- Verbose error messages (schema/stack/data disclosure, and error oracles for schema recovery).
- `node(id:...)` (Relay) or `_service`/`_entities` (Apollo Federation) present (extra exposure surfaces).
