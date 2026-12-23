---
name: graphql
description: Use when an application exposes a GraphQL API (a single endpoint such as /graphql, /api, /graphql/v1 that answers POST JSON queries and mutations, confirmed by the universal query {__typename}) and you want to find and exploit its weaknesses. Covers endpoint discovery (common suffixes, JS-file hunting, method switching, engine fingerprinting), schema discovery via introspection and its defenses (whitespace/newline-after-__schema bypass, GET/urlencoded transport) plus schema recovery when introspection is off (Apollo field suggestions / Clairvoyance, error oracles, passive capture), access-control flaws (unsanitized-argument IDOR by changing an id, exposure of hidden/private fields like postPassword or credentials, field-level authorization bypass / parameter smuggling by adding a sensitive field to a reachable object, authorization traversal through nested relationships, Relay node(id:) and Apollo Federation _service/_entities exposure), mutation mass assignment (injecting role:Admin), alias-based batching to bypass per-request rate limits and brute-force logins, denial of service via deep/nested/circular queries and alias/array-batch/directive/field-duplication amplification, GraphQL CSRF when the endpoint accepts x-www-form-urlencoded or GET and has no token, and injection pass-through where resolver arguments reach SQL/NoSQL/OS/XSS/file sinks. Research/methodology only: it does not send requests to live targets.
---

# GraphQL API vulnerabilities

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's GraphQL topic and its
five-lab ladder; YesWeHack's hacking-GraphQL guide; HackTricks' full catalogue; the OWASP GraphQL cheat
sheet; chs.us's testing tutorial; Vaadata; WunderGraph's 13-vulnerabilities taxonomy; a PortSwigger
all-labs walkthrough; and Jon Bottarini's real New Relic "parameter smuggling" authorization bypass).
Every pattern traces to `sources.md`.

**The one idea:** GraphQL is one endpoint that lets the client ask for **exactly the fields and objects it
names**, in any combination, in a single request. That flexibility is the vulnerability surface. The
server must, on every field and every resolver, decide *what this caller is allowed to ask for* and *how
much work it will do*, and it usually does not do this consistently. So GraphQL bugs cluster into three
moves:
- **Learn the schema** (introspection, suggestions, error oracles) so you know every field, argument,
  query and mutation, including the ones the UI never calls.
- **Ask for what you should not get**: change an `id` argument (IDOR), request a hidden/private field,
  add a sensitive field to an object you can already reach (field-level authz bypass / parameter
  smuggling), traverse a relationship to a protected object, or inject a privileged field into a mutation
  (mass assignment).
- **Abuse the request shape**: pack many operations into one request with **aliases/batching** (bypass
  rate limits, brute-force logins), amplify work for **DoS**, or deliver the request cross-site as
  **CSRF** when the endpoint accepts a simple content type.

**Exploit = map the schema, then abuse per-field authorization (read/modify data you should not) or the
request shape (batching / DoS / CSRF).** GraphQL rarely has its own authentication bug; it exposes the
access-control and input-validation gaps the developers left in the resolvers.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Introspection,
IDOR probes, and batching run against real data and real resolvers, and a DoS amplifier can take a service
down, so prove any of this only on a sanctioned lab (PortSwigger) or an authorized target, keep batching
small, and never run a real DoS payload against a site you do not control. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "reach the single endpoint, map the schema, and abuse per-field authz or
request shape". The underlying flaws it surfaces belong to sibling skills: object/function-level authz is
`access-control`, the id-swap IDOR is `idor`, a resolver argument reaching a query/shell/parser is `sqli`
/ `nosqli` / `os-command-injection` / `ssrf`, a field rendered into HTML is `xss`, a mutation that over-
writes attributes is the mass-assignment case of `access-control`/`business-logic`, the forged cross-site
request is `csrf`, and a GraphQL-over-WebSocket hijack is the CSWSH case of `cors`/`websockets`. Here
GraphQL is the delivery surface and the schema map; the sink is the sibling bug.

## 1. Recognize it

- **One endpoint, many operations.** Find it: probe `/graphql`, `/api`, `/api/graphql`, `/graphql/api`,
  `/graphql/graphql`, `/graphql/v1`, `/graphiql`, `/v1/explorer`, `/graphql.php` (SecLists has more), and
  hunt JS files for `query`, `mutation`, `graphql`. Confirm with the **universal query**
  `query{__typename}` -> `{"data":{"__typename":"query"}}`. Non-GraphQL requests often error "query not
  present" (itself a tell). Try alternate methods: GET and POST `x-www-form-urlencoded`, since prod should
  only accept JSON POST.
- **The schema is the map.** If introspection is on, you get every type, field, query and mutation,
  including hidden ones. If it is off, suggestions/error oracles still leak it. Fingerprint the engine
  (`graphw00f`) to know its defaults.
- **Tells of a bug**: sequential ids in responses with gaps (hidden objects), a response object that
  carries more fields than the UI shows, a login/password-reset done as a mutation (batching target), an
  endpoint that answers `x-www-form-urlencoded` (CSRF), verbose errors (schema/data leak).

## 2. Where it hides

Any GraphQL-backed feature: user management, blog/content, search, checkout, admin panels, and especially
**auto-generated schemas** (Hasura/PostGraphile-style) and **federated gateways** (Apollo Federation)
that expose far more than the UI uses. High-value spots: queries that take an object `id`/`internalId`
argument (IDOR), objects whose resolvers return credential/secret fields (`postPassword`, `token`,
`licenseKey`, `email`, `role`), mutations that accept a user object (mass assignment), login/OTP mutations
(alias batching), and any resolver argument that flows into a database, shell, file path, or HTML sink.

## 3. Test methodology

1. **Find the endpoint** (section 1) and confirm with `{__typename}`.
2. **Map the schema.** Run the introspection probe `{__schema{queryType{name}}}` then the full
   introspection query (drop `onOperation`/`onFragment`/`onField` if it fails); visualize with Voyager/
   InQL. If blocked, bypass with a newline/space after `__schema`, switch to GET/urlencoded, or recover
   via suggestions (Clairvoyance), error oracles, passive capture, and JS review.
3. **Hit arguments (access control).** Change an `id`/`internalId` to another user's (IDOR). Query hidden
   ids revealed by gaps. Request private fields directly (credentials, postPassword). Add a sensitive
   field to an object you can already reach (parameter smuggling). Traverse nested relationships and the
   Relay `node(id:)` interface to protected objects. Diff admin-vs-low-priv queries.
4. **Hit mutations.** Inject privileged input fields (`role:"Admin"`) for mass assignment; run mutations
   your role should not (BFLA).
5. **Abuse request shape.** Build one request with many **aliases** (`a1:login(...) a2:login(...)`) to
   brute-force a login or check many codes past a per-request rate limit; test **DoS** amplifiers (deep/
   circular queries, alias/array-batch/directive/field-duplication) carefully; test **CSRF** by sending
   the mutation as `x-www-form-urlencoded` or GET and, if accepted, delivering an auto-submitting form.
6. **Follow the sink.** Put injection payloads in resolver arguments (SQLi/NoSQLi/OS/SSRF) and XSS
   payloads in fields that get rendered.
7. **Prove impact**: read another user's/admin's data, change a victim's state, or demonstrate the
   downstream sink; not just a 200.

## 4. Known techniques (summary)

**Discovery:** universal `{__typename}`, suffix brute force, JS hunting, method switching, `graphw00f`
fingerprint. Detail in `references/recognizing-and-discovery.md`.

**Schema:** full introspection query; defense bypass (whitespace/newline after `__schema`, GET/urlencoded);
recovery without introspection via Apollo suggestions/Clairvoyance, error oracles, passive capture, JS.
Detail in `references/schema-discovery-and-introspection.md`.

**Access control:** argument IDOR; hidden/private-field exposure; field-level authz bypass / parameter
smuggling (New Relic `licenseKey`); authorization traversal through nested relationships; Relay `node(id:)`
and Apollo Federation `_service{sdl}`/`_entities` exposure; mutation mass assignment; empty-string/wildcard
filter args and path enumeration for bulk extraction. Detail in
`references/access-control-idor-and-mass-assignment.md`.

**Request shape:** alias-based batching to bypass per-request rate limits and brute-force; DoS amplifiers
(deep/circular, alias overloading, array batching, directive overloading, field duplication); GraphQL CSRF
(urlencoded/GET, no token); injection pass-through (SQLi/NoSQLi/OS/SSRF/XSS/file via resolver args);
persisted-query/APQ bypass; multipart `Upload`-scalar abuse; CSWSH. Detail in
`references/batching-dos-csrf-and-injection.md`.

**Impact:** information disclosure, IDOR/BOLA/BFLA, privilege escalation, mass assignment, auth/rate-limit
bypass, CSRF-driven account changes, DoS, and injection/RCE via sinks.

## 5. Common false positives

- **Introspection "enabled" on a public API that intends it.** A public GraphQL API may deliberately allow
  introspection; the finding is only the private FIELDS it exposes, not introspection itself. Show a
  sensitive field, not just `__schema`.
- **Field suggestions are intended behaviour.** Using them for recon is fine, but "suggestions enabled" is
  informational unless it reveals genuinely sensitive schema.
- **A hidden-looking field that is actually authorized/empty.** You added a field and got a value, but any
  user is meant to see it. Confirm it is data your account should not have (diff against a second account).
- **An IDOR that returns only your own objects.** Changing the id returns 403/null or only your records;
  not a finding. Confirm you read ANOTHER user's data.
- **Mass-assignment field ignored.** You added `role:"Admin"` but the server drops it (role unchanged).
  Confirm the privilege actually changed.
- **Batching that the server rejects or that is rate-limited per operation.** If the limiter counts
  operations (not HTTP requests), aliases do not help; confirm success:true on a brute-forced alias.
- **CSRF where the endpoint only accepts JSON with content-type validation.** Then it is not forgeable;
  the simple-request/urlencoded path must actually work.

## 6. Reporting

Lead with the **move** (which of: IDOR via argument, private-field exposure, parameter smuggling, authz
traversal, mass assignment, batching rate-limit bypass, DoS, CSRF, injection) and the **impact** (the
other user's/admin's data you read, the state you changed, the brute-forced credential, the sink you
reached). Show the exact query/mutation, the endpoint and method, and the response proving the unauthorized
result, plus a diff against a properly-authorized account where relevant. For batching, show the single
request and the `success:true` alias. For CSRF, include the hosted PoC and the content-type that made it
work. For a smuggled field, show the same query with and without the field. State severity as access
control / ATO / mass data exposure / DoS, not "GraphQL misconfiguration". Give the fix: enforce
authorization at every field/resolver (not just the endpoint); disable introspection and suggestions on
private APIs and review public schemas for private fields; limit query depth, operation/alias count, bytes,
and apply cost analysis + rate limiting that counts operations; accept only JSON POST with content-type
validation and a CSRF token; validate resolver arguments against injection; and lock down federation and
generated schemas. Detail in `references/methodology-tooling-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (9 sources, 9 extracted notes) with links.
