# Content-type, JSON, and GraphQL CSRF

APIs are wrongly assumed CSRF-safe because "JSON needs a CORS preflight, which blocks cross-origin."
Two things break that assumption: servers that accept **form-sendable content types**, and the fact
that **sending** a request cross-origin is not blocked by CORS (only reading the response is, and
CSRF doesn't need to read).

## Why "JSON API = safe" is wrong
An HTML form can only send three content types without a CORS preflight ("simple request"):
`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`. If the server parses the
body under any of these, a cross-origin form submits it with the victim's cookie and no preflight.

## Content-type attacks (in order)
1. **Resend as `application/x-www-form-urlencoded`.** Many "JSON" endpoints have middleware that also
   parses form data (Doyensec: GraphQL `query=` as urlencoded; Khan Academy #419891: form-urlencoded
   XHR). A normal auto-submit form works.
2. **`text/plain` JSON smuggle.** If the server requires a JSON body, force `enctype="text/plain"`
   and split the JSON across an input's `name` and `value` so the browser serializes `name=value`
   into a valid JSON string:
```html
<form action="https://api.target.com/profile/update" method="POST" enctype="text/plain">
  <input name='{"new_email":"attacker@evil.com","x":"' value='y"}'>
</form>
<script>document.forms[0].submit()</script>
<!-- body sent: {"new_email":"attacker@evil.com","x":"=y"} -->
```
   Works if the parser tolerates the junk key or trailing characters.
3. **`text/plain; <param>` simple-request trick (same-site).** CORS "simple request" only checks the
   type+subtype, not the MIME parameter. `Content-Type: text/plain; application/json` is a simple
   request (type=text/plain) that a server using `contains(ct,"json")` dispatch parses as JSON
   (Grafana CVE-2022-21703). Usable from a same-site foothold (fetch) to beat a SameSite-only +
   JSON-only defense.
4. **CORS-enabled JSON CSRF.** If the API has a CORS misconfig that reflects arbitrary origins with
   `Access-Control-Allow-Credentials: true`, a credentialed `fetch` with real `application/json`
   works (and can read the reply). This is really a CORS bug - see the `cors` skill:
```html
<script>fetch('https://api.target.com/transfer',{method:'POST',credentials:'include',
  headers:{'Content-Type':'application/json'},body:JSON.stringify({to:'attacker',amount:1000})})</script>
```

## GraphQL CSRF
GraphQL is widely (wrongly) believed CSRF-safe. Test every angle:
1. **GET for query AND mutation.** Exposed **GraphiQL** allows mutations over GET. A plain
   `<form method="GET" action="/graphql">` or `<iframe src="/graphql?query=mutation...&variables=...">`
   fires it. GitLab #1122408: a mutation sent as GET skipped the `X-CSRF-Token` check entirely.
2. **POST content-type confusion.** Resend the `{"query":"..."}` body as `application/x-www-form-
   urlencoded` (`query=<urlencoded>`) or `text/plain`. Middleware often still parses it (Doyensec).
3. **State-changing operation implemented as a `query`.** Servers block mutations over GET but a
   state-changing *query* slips through. Enumerate operation names (InQL / introspection) to find
   them; a guessable `id`/variable makes the PoC.
4. **XS-Search.** A GET-CSRF-able GraphQL query (e.g. `isEmailAvailable(email:"x")`) is a timing
   oracle: force the victim to run it and infer success from response timing to enumerate private
   data.
5. **`csrf_exempt` / disabled protection.** Some deployments explicitly disable CSRF on the GraphQL
   view (e.g. graphene-django `csrf_exempt`).

Scope: GraphQL CSRF is **system-wide** (every mutation), unlike classic CSRF's handful of endpoints.

## Tooling
Burp "Generate CSRF PoC" (urlencoded/form bodies), InQL (GraphQL enumeration + CSRF helpers),
BatchQL (GraphQL GET/POST CSRF indicator), XSRFProbe / Bolt (crawl + test). Treat scanner output as
an indicator; confirm manually that the state change really happened.
