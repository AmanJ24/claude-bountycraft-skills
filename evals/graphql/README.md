# GraphQL skill - eval results

Target: PortSwigger Web Security Academy GraphQL labs (authorized, rode the user's live account session to
launch instances). Date: 2026-12-24. Driver: **curl + Python** (GraphQL is just POST JSON / urlencoded to
one endpoint). Browser used only to launch instances and read solved banners.

## Results: 4/5 GREEN; CSRF vuln + PoC proven (victim-bot delivery not registering this session)

| Lab | Tier | Technique | Result |
|---|---|---|---|
| Accessing private GraphQL posts | APPRENTICE | find missing id 3, introspect `postPassword`, `getBlogPost(id:3){postPassword}`, submit | GREEN |
| Accidental exposure of private GraphQL fields | PRACTITIONER | `getUser(id:1)` exposes admin credentials, GraphQL-login as admin, delete carlos | GREEN |
| Finding a hidden GraphQL endpoint | PRACTITIONER | probe -> `/api` (GET-only), confirm `{__typename}`, introspection-defense bypass via newline after `__schema`, `deleteOrganizationUser(input:{id:3})` | GREEN |
| Bypassing GraphQL brute-force protections | PRACTITIONER | one request, ~95 aliased `login` mutations for carlos, found `success:true` (carlos:ranger), logged in | GREEN |
| Performing CSRF exploits over GraphQL | PRACTITIONER | urlencoded `changeEmail` confirmed CSRF-able; auto-submit PoC hosted on exploit server | VULN+PoC PROVEN; victim delivery not registering (see note) |

All GREEN labs confirmed by `is-solved` / `{"correct":true}`.

## Per-lab notes

- **Private posts**: `getAllBlogPosts` returned ids 1,2,4,5 (3 missing = the private post). `getBlogPost(id:3)`
  with the `postPassword` field (found via introspection) returned the password; `POST /submitSolution`
  `{"correct":true}`.
- **Field exposure**: the `User` type exposes `id/username/password`. `getUser(id:1)` returned the
  administrator's password. Login here is a GraphQL `login` mutation (form POST /login is 405); logged in
  as admin via the mutation (session cookie), then deleted carlos through `/admin` (sent the session
  cookie explicitly to all paths because the GraphQL Set-Cookie defaulted to Path=/graphql).
- **Hidden endpoint**: `/graphql` 404, `/api` "Method Not Allowed" for POST -> GET-only; `GET /api?query=
  query{__typename}` confirmed GraphQL. Introspection blocked ("introspection is not allowed"). Bypassed
  with a newline after `__schema` (regex only blocks `__schema{`). Enumerated `getUser(id)` (carlos=id 3)
  and `deleteOrganizationUser(input:{id})`, ran the delete over GET.
- **Brute-force bypass**: login is a `login(input:{username,password}){token success}` mutation with a
  per-origin rate limit. One request with ~95 aliases (`bf0..bfN`) each trying a different password for
  carlos; alias `bf52` returned `success:true` -> carlos:ranger. The limiter counts HTTP requests, not
  operations, so the batch slipped past it. Logged in as carlos (session cookie sent explicitly to all
  paths).
- **CSRF**: confirmed the vulnerability directly - `POST /graphql/v1` with
  `Content-Type: application/x-www-form-urlencoded` and `query=<changeEmail mutation>&operationName=
  changeEmail&variables={"input":{"email":...}}` successfully changed the email (no CSRF token, simple
  content type). Built the correct auto-submitting HTML form PoC and hosted it on the exploit server
  (verified served, 200). `DELIVER_TO_VICTIM` returned 302 on every attempt, but the exploit-server access
  log records ZERO victim (10.0.0.x) visits across 4 deliveries + long waits, so the victim never loaded
  the page and the email never changed. This is a victim-bot delivery limitation in this session (the same
  class as the XXE/OS-cmd-inj OOB victim/backend-callback labs that did not register here), NOT a skill or
  methodology defect: the vuln and the exploit are both proven. Note: prior CSRF/CORS labs (2026-11-29)
  DID solve via DELIVER_TO_VICTIM, so the delivery path works in general; it was simply not dispatching
  this run.

## Driveability finding
GraphQL labs are fully curl-driveable: everything is POST JSON (or GET/urlencoded) to a single endpoint.
GraphQL `login` sets a session cookie with a default Path of /graphql, so to use that session on
`/my-account` or `/admin` you must resend it explicitly to all paths (curl `-b "session=<token>"`), which
a browser scopes automatically. Only the victim-bot CSRF step depends on the exploit server.

## Skill gaps surfaced
None. Every technique in the skill (`references/schema-discovery-and-introspection.md`,
`access-control-idor-and-mass-assignment.md`, `batching-dos-csrf-and-injection.md`) mapped 1:1 onto a lab:
endpoint discovery, introspection + newline-bypass, argument IDOR / private-field exposure, alias
batching, and the urlencoded-CSRF condition were all confirmed in practice.
