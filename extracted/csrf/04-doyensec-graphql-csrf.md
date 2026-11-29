# Extract: Doyensec - GraphQL CSRF

- **Vuln type / sub-variant:** GraphQL CSRF (POST content-type bypass; GET-for-query/mutation; state-changing-query); XS-Search via GET CSRF.
- **Target type:** GraphQL endpoints (`/graphql`), exposed GraphiQL consoles, misconfigured `csrf_exempt` views.
- **Recon signal:** `/graphql` accepts `application/x-www-form-urlencoded` or `text/plain` as well as JSON; GraphiQL reachable; a state-changing operation implemented as a `query`; GET accepted for mutations.
- **Root cause:** Middleware parses non-JSON formats (urlencoded/multipart/text-plain); resolvers decoupled from app layer so any query/mutation runs; devs assume "JSON-only = CSRF-safe"; explicit `csrf_exempt`.
- **Exploitation steps:** send the GraphQL query as form-urlencoded POST (Burp Generate CSRF PoC on the `query=` param); or GET via `<iframe src="/?query=mutation...&variables=...">`; enumerate query names (InQL) to find state-changing queries; for XS-Search, time a boolean GET query to enumerate private data.
- **Bypasses used:** urlencoded/text-plain POST instead of JSON; GET for mutations (GraphiQL allows it); guessable `id` in variables.
- **Impact:** Any mutation on the victim's behalf (file upload, SetUserEmail -> ATO); system-wide (all ops), not a single endpoint; XS-Search enumerates private users/data.
- **Bounty:** n/a (research; ~50% of 30 tested endpoints XS-Search-able, ~10% CSRF).
- **One-line lesson:** GraphQL is CSRF-able whenever middleware accepts a form-sendable content type or GET for mutations; and a GET-CSRF-able GraphQL query is an XS-Search oracle.
- **Source:** Doyensec - That single GraphQL issue that you keep missing. https://blog.doyensec.com/2021/05/20/graphql-csrf.html
