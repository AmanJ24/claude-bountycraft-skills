# Request-shape abuse: batching, DoS, CSRF, injection, and transport tricks

GraphQL lets one request carry many operations and arbitrary field shapes. That is a second attack surface
independent of access control.

## Alias-based batching (rate-limit bypass / brute force)
A GraphQL object cannot repeat a field name, but ALIASES let you include the same field many times:
```
query { a1:login(input:{username:"carlos",password:"123456"}){token success}
        a2:login(input:{username:"carlos",password:"password"}){token success}
        ... aN:login(...){token success} }
```
A rate limiter that counts HTTP REQUESTS (not operations) is bypassed: hundreds of logins / code checks in
one request. PortSwigger's brute-force lab: build ~100 aliases from a password list and read the alias
whose response has `success:true`. Also used to validate discount codes, enumerate, or confirm records en
masse. Some engines also support array batching (`[{query...},{query...}]`) for the same effect.

## Denial of service (amplification)
Without depth/complexity limits, one small request forces huge server work:
- **Deep / nested / circular queries**: follow a cyclic relationship (`posts{author{posts{author{...}}}}`)
  to explode the response.
- **Alias overloading**: thousands of aliases of an expensive field in one request.
- **Array-based query batching**: a JSON array of many operations.
- **Directive overloading**: repeat a directive (`@include(if:true) @include(if:true) ...`) thousands of
  times to overwhelm the parser.
- **Field duplication**: repeat the same field many times.
Test these cautiously and never run a real DoS payload against a target you do not own; a single
moderate-size proof is enough to demonstrate the missing limit.

## GraphQL CSRF
If the endpoint does NOT validate content type and has no CSRF token, a browser can be made to send a
state-changing mutation cross-site. JSON POST with content-type validation is safe; but `GET` or
`Content-Type: application/x-www-form-urlencoded` are browser-sendable. Convert the mutation to a
urlencoded body:
```
query=<url-encoded mutation>&operationName=changeEmail&variables=%7B%22input%22%3A%7B%22email%22%3A%22a%40b.c%22%7D%7D
```
then host an auto-submitting form on the exploit server and deliver it. Also test whether GET executes
mutations (some engines run mutations over GET, which is both CSRF-able and cacheable). (Cross-ref `csrf`.)

## Injection pass-through
Resolver arguments are untrusted input that often flow straight into a backend:
- SQL / NoSQL in a query arg -> `sqli` / `nosqli`.
- OS command in an arg -> `os-command-injection`.
- URL/host in an arg (a resolver that fetches) -> `ssrf`.
- A field rendered into HTML -> stored/reflected `xss`.
- A filename/upload arg -> file upload + path traversal.
Put the sibling-skill payload in the argument; GraphQL is just the carrier.

## Transport / protocol extras
- **Persisted queries / APQ** are a performance feature, NOT a security boundary; you can usually still
  send arbitrary operations, so do not assume an APQ-only endpoint is locked down.
- **Multipart `Upload` scalar**: the GraphQL multipart spec exposes a file-upload mutation path; abuse it
  as a normal upload bug (content-type/extension/path checks).
- **Subscriptions over WebSocket**: if the WS handshake does not check Origin, a malicious page can open a
  credentialed subscription (cross-site WebSocket hijacking); cross-ref `cors`/websockets.
