# Impacts of a confirmed desync, and reporting

Once a desync is confirmed, the smuggled prefix is prepended to the NEXT request on the connection. The
impact is what that prefix does to the next user.

## Impact catalogue
- **Bypass front-end security controls**: the front-end enforces auth/WAF/access control and the back-end
  trusts forwarded requests. Smuggle a request to a restricted URL:
  ```
  POST /home ... Content-Length: 62 / Transfer-Encoding: chunked
  0

  GET /admin HTTP/1.1
  Host: vulnerable-website.com
  Foo: xGET /home HTTP/1.1
  Host: vulnerable-website.com
  ```
  Front-end sees /home; back-end sees /admin and serves it.
- **Bypass client-cert (mutual TLS) auth**: the front-end appends `X-SSL-CLIENT-CN` from the cert and
  overwrites any client-supplied one - but smuggled requests are hidden from the front-end, so your
  injected `X-SSL-CLIENT-CN: administrator` reaches the back-end unchanged.
- **Reveal front-end request rewriting**: smuggle a POST that reflects a parameter, with that parameter
  LAST and an oversized Content-Length; the next request's rewritten form (X-Forwarded-For,
  X-SSL-CLIENT-CN, user id, TLS headers) is appended into the reflected parameter and echoed back.
  Increase CL gradually to read more.
- **Capture other users' requests (session theft)**: smuggle a store-text request (comment/profile) with
  the data parameter last and an oversized Content-Length; the back-end waits, so the NEXT victim's
  request (including Cookie: session=...) is appended into the stored value. Read it back. Capture ends at
  the parameter delimiter (`&`). High impact: mass account takeover.
- **Reflected XSS without interaction**: smuggle a request carrying an XSS payload (even in a header like
  User-Agent); the next user's response reflects it. No victim click needed, and reaches header-based XSS.
- **On-site redirect -> open redirect**: if the app redirects using the Host header, smuggle a request
  with `Host: attacker.com`; the next user's resource request (e.g. a JS import) is 301'd to the attacker,
  who serves malicious JS -> full compromise. Root-relative redirects can become open redirects via a
  `//attacker.com/path` protocol-relative path.
- **Web cache poisoning (persistent)**: smuggle the off-site-redirect request followed by a request for a
  cached static resource; the redirect response is cached against that static URL and served to all later
  users. (Cross-ref `web-cache-poisoning`.)
- **Web cache deception (data theft)**: smuggle a request for sensitive user content (/private/messages);
  the victim's appended request+cookies make the back-end return THEIR data, cached against the attacker's
  static URL for retrieval.
- **Client-side desync**: reach single-server / otherwise-unreachable sites via a victim's browser
  (0-click).

## Reporting
State the **desync class** + how it was detected/confirmed + the **impact**:
1. Class: CL.TE / TE.CL / TE.TE / CL.0 / H2.0 / HTTP/2-downgrade / client-side, with the exact raw
   request(s) (byte-accurate CL and chunk sizes), HTTP version, and how they were sent (single reused
   connection / Burp settings).
2. Detection evidence: the timing delay (vs a control) and the single-connection follow-up response (404
   / reflected prefix) proving the smuggled prefix took effect; note you ruled out pipelining.
3. Impact: control bypass to a named restricted endpoint, a captured session token, a poisoned cache
   entry, deceived-cache data theft, no-interaction XSS, or open redirect - demonstrated only within the
   authorized test, never against real users or a shared production cache.
4. Severity: front-end-control bypass / mass session theft / persistent cache poisoning / client-side ATO
   - typically critical. Not "header parsing quirk".

## Fixes to recommend
- Use HTTP/2 end-to-end; disable HTTP downgrading. If you must downgrade, validate the rewritten HTTP/1.1
  request: reject newlines in headers, colons in header names, and spaces in the request method.
- Front-end normalizes ambiguous requests; back-end rejects any still-ambiguous request and CLOSES the TCP
  connection.
- Never assume a request has no body (root cause of CL.0 and client-side desync).
- Discard the connection on server-level exceptions; enable upstream HTTP/2 for forward proxies.
- Disabling back-end connection reuse mitigates some attacks but NOT request tunnelling.

## Testing discipline (critical for this class)
Smuggling hits OTHER users and shared caches. Timing-detect first (no victim impact), confirm with a
harmless prefix, and run impact PoCs only against an authorized target during an agreed window - never
capture real users' requests or poison a production cache.
