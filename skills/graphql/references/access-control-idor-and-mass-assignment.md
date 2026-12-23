# Access control: IDOR, private fields, parameter smuggling, traversal, mass assignment

GraphQL has no built-in access control; authorization lives in hand-written resolvers, and gaps there are
the highest-value GraphQL bugs. The core move: ask for data or actions the server should refuse you.

## Unsanitized-argument IDOR
A resolver that fetches an object directly from a client-supplied argument, without checking ownership, is
an IDOR. Change the id:
```
query { currentUser(internalId: 1337) { role name email token } }   # change 1337 to another user
query { product(id: 3) { id name listed } }                         # fetch a hidden/delisted object
```
Sequential ids with a gap in a list response point straight at hidden objects. (Cross-ref `idor`.)

## Hidden / private field exposure
Introspection reveals fields the UI never requests. Just ask for them:
```
query { getBlogPost(id: 3) { title postPassword } }   # secret field on a public type
query { getUser(id: 1) { username password } }        # credential fields exposed by the resolver
```
PortSwigger's "accidental field exposure" lab: `getUser(id:1)` returns the administrator's credentials.

## Field-level authorization bypass (parameter smuggling)
Authorization is often enforced at the endpoint/top-level query but NOT at each field resolver. Add a
sensitive field to an object you are already allowed to query:
```
query { currentUser { email currentAccount { name licenseKey capabilities{name} } } }
```
Jon Bottarini's real New Relic bug: a restricted user could not view the account `licenseKey` in the UI,
but adding `licenseKey` inside the already-allowed `currentAccount` returned it (admin-only secret). Method:
diff the queries an ADMIN sends vs a low-priv user, then add the admin-only fields to low-priv queries.

## Authorization traversal (nested relationships)
Even if an object is protected on a direct query, you may reach it by traversing a relationship from an
object you ARE allowed: `me { organization { members { email ssn } } }`. If per-relationship authz is
missing, the nested path leaks the protected data. (WunderGraph calls this authorization traversal.)

## Relay node(id:) and Apollo Federation
- **Relay global object id**: `node(id: "<base64 type:id>")` fetches any object by a global id that often
  base64-decodes to a guessable `Type:123`. An object blocked on its named query may be reachable via
  `node`. Enumerate by decoding/forging ids.
- **Apollo Federation**: `query { _service { sdl } }` dumps the subgraph schema; `_entities(representations:
  [...])` fetches entities directly, frequently without the gateway's auth. Test both on federated APIs.

## Mutation mass assignment
Mutations that bind a whole input object may accept fields the client should not set:
```
mutation { registerAccount(nickname:"x", email:"x@y.z", password:"P@ss", role:"Admin") { user{role} } }
```
If the response shows `role:"Admin"`, the privileged field was applied. (Cross-ref `access-control`/
`business-logic` mass assignment.)

## Bulk-extraction tricks
- **Empty-string / wildcard filter args**: pass `""` or a regex-wildcard to a filter/search argument to
  dump all records (`users(filter:"")`), bypassing an intended narrowing.
- **Path enumeration / projection abuse**: walk nested object relationships and request fields the UI
  hides to pull sensitive data from reachable roots.
- **edges/nodes (Relay connections)**: iterate `edges{node{...}}` with large `first:`/`after:` to page
  through everything.

## Confirming
An access-control finding requires proving you read ANOTHER user's (or admin's) data, changed state you
should not, or reached a protected object. Diff against a second, properly-authorized account; a field
that every user may see, or an id that returns only your own records, is a false positive.
