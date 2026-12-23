---
name: http-request-smuggling
description: Use when a website is served through a chain of HTTP servers (a CDN, load balancer, or reverse proxy in front of one or more back-end servers, visible from Via / X-Cache / X-Forwarded-* / Server:cloudflare / cloud headers) that reuse back-end connections, and you want to desynchronize how the front-end and back-end determine where one request ends and the next begins so attacker bytes are prepended onto another user's request. Covers the classic HTTP/1 CL.TE, TE.CL, and TE.TE desyncs (with Transfer-Encoding header obfuscations), CL.0 and H2.0 desyncs where a server ignores the body, HTTP/2 request smuggling and HTTP/2-to-HTTP/1 downgrade smuggling (H2.CL, H2.TE, CRLF/header-injection that splits on downgrade), connection-state and connection-locked attacks, client-side desync (poisoning a victim's own browser connection, reaching single-server and otherwise-unreachable sites), and pause-based desync; reliable timing-based detection and single-connection confirmation (distinguishing genuine desync from HTTP/1.1 pipelining artifacts); and the impacts: bypassing front-end security controls and client-cert auth, revealing front-end request rewriting, capturing other users' requests and session tokens, no-interaction reflected XSS, turning on-site redirects into open redirects, and web cache poisoning and web cache deception. NOTE its evaluation is Burp-gated (needs Burp Repeater single-connection send, Turbo Intruder, the HTTP Request Smuggler extension, or the single-packet / HTTP/2-downgrade primitives). Research/methodology only: it does not send requests to live targets.
---

# HTTP request smuggling (desync)

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's request-smuggling
topic, exploiting, and CL.0 pages; James Kettle's two foundational PortSwigger Research papers "HTTP
Desync Attacks: Request Smuggling Reborn" (2019) and "Browser-Powered Desync Attacks" (2022); HackTricks'
full catalogue; and a real bug-bounty-oriented walkthrough). Every pattern traces to `sources.md`.

**The one idea:** modern sites chain servers - user -> front-end (CDN / load balancer / reverse proxy) ->
back-end - and the front-end sends many requests down one reused back-end connection. The two servers
must agree on **where each request ends**. HTTP/1 gives two ways to say that (`Content-Length` and
`Transfer-Encoding: chunked`), and servers can be made to disagree (or to ignore the body entirely). When
they disagree, part of the attacker's request is left on the connection and **prepended to the next
request** - which is some other user's. One ambiguous request poisons the next victim's request.

Every desync is a disagreement between what the front-end thinks the request length is and what the
back-end thinks:
- **CL.TE / TE.CL / TE.TE**: front-end and back-end split on Content-Length vs Transfer-Encoding (or an
  obfuscated TE).
- **CL.0 / H2.0**: the back-end ignores the body (treats length as 0) while the front-end honors it - no
  CL/TE conflict, a browser-compatible request.
- **HTTP/2 downgrade (H2.CL / H2.TE / CRLF injection)**: an HTTP/2 front-end rewrites to HTTP/1 for the
  back-end, reintroducing ambiguity or letting injected CRLF/headers split a request.
- **Client-side / pause-based desync**: a normal browser request poisons the victim's own connection,
  reaching single-server and unreachable sites.

**Exploit = make the front-end and back-end disagree on request boundaries so your smuggled prefix is
prepended to the next user's request -> bypass front-end controls, capture that user's request (session
theft), poison/deceive the cache, or deliver XSS/redirect to them with no interaction.**

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. A desync hits
OTHER real users' requests (capturing their sessions, poisoning a shared cache for everyone), so it is
among the most dangerous classes to test carelessly. Prove any of this only on a sanctioned lab
(PortSwigger) or a target you are explicitly authorized to test, during an agreed window, using the
non-destructive timing-detection-first methodology, and never poison a shared cache or capture real
users' requests outside an authorized test. See `../../CLAUDE.md`.

**Scope boundary:** smuggling is the delivery primitive; the payoff overlaps sibling skills. The cached
malicious response is `web-cache-poisoning`; stealing a victim's cached authenticated page is its twin
web-cache-deception; the reflected-XSS payload it delivers is `xss`; the open redirect it turns malicious
is its own bug; bypassing a front-end WAF/auth overlaps `access-control`. Here the desync is what lets you
reach or attack the next user; the sink is the sibling bug.

## 1. Recognize it

- **A server chain**: look for front-end/proxy evidence in responses - `Via`, `X-Cache`, `X-Forwarded-For
  /Host/Proto`, `X-Amz-Cf-Id` (CloudFront), `Server: cloudflare`, Fastly/Akamai/Varnish headers, cloud
  hosting. No front-end + connection-reusing back-end means no classic smuggling (but client-side desync
  can hit single-server sites).
- **Connection reuse**: the back-end keeps the connection open for multiple requests (keep-alive). This
  is the medium the smuggled bytes travel on.
- **HTTP/1 on the back-end**: classic CL/TE needs HTTP/1 somewhere. An HTTP/2 front-end over an HTTP/1
  back-end (downgrade) is a prime target. HTTP/2 end-to-end is immune.
- **Tells**: endpoints that ignore the body (static files, server-level redirects, non-POST handlers) are
  CL.0 candidates; a front-end that enforces auth/WAF while the back-end trusts forwarded requests is a
  control-bypass target.

## 2. Where it hides

Any CDN/LB/reverse-proxy-fronted application, especially: login/auth and admin endpoints protected only
at the front-end; static-file and redirect endpoints (CL.0); HTTP/2 front-ends that downgrade to HTTP/1
back-ends; and anything that caches responses (for cache poisoning/deception). The highest impact is on
high-traffic sites where capturing the next user's request yields live session tokens (mass ATO) or where
a poisoned cache entry is served to everyone. Client-side desync additionally exposes single-server sites
and lets you attack a site via a victim's browser.

## 3. Test methodology (timing-first, non-destructive)

1. **Map the chain.** Confirm a front-end/proxy (headers above) and back-end connection reuse. Decide
   HTTP/1 vs HTTP/2 (switch Burp Repeater to HTTP/1 for classic CL/TE; keep HTTP/2 to test downgrade).
2. **Detect with TIMING (safe).** Send a probe that, if a desync exists, makes the back-end BLOCK waiting
   for bytes that never come, producing a measurable delay on YOUR request (not a victim's). E.g. a CL.TE
   probe whose chunked body never terminates, or a TE.CL probe with an oversized chunk size. A delay
   signals the desync without poisoning anyone.
3. **Confirm on one connection (harmless prefix).** Send the attack request then a NORMAL follow-up on
   the SAME connection (Burp: group + "send group in sequence (single connection)"; or keep-alive). An
   abnormal follow-up response (404 to a smuggled `GET /hopefully404`, or your prefix reflected) confirms
   the desync. Distinguish a real desync from mere HTTP/1.1 pipelining with clean-vs-dirty probes.
4. **Classify.** CL.TE, TE.CL, TE.TE (which TE obfuscation works), CL.0 (back-end ignores the body),
   H2.0 / HTTP/2-downgrade, or client-side.
5. **Explore + rewrite.** Reveal how the front-end rewrites requests (reflect-a-parameter trick) so your
   smuggled request includes the headers the back-end expects.
6. **Exploit** the confirmed desync for a concrete impact (section 4), keeping it to your own test
   requests where possible.
7. **Prove impact** on the authorized target only; never capture real users' requests or poison a shared
   cache outside the test.

## 4. Known techniques (summary)

**Classic HTTP/1:** CL.TE, TE.CL, TE.TE with TE obfuscations (`xchunked`, space-before-colon, duplicate
TE, tab, leading space, `X: X[\n]Transfer-Encoding: chunked`, newline-before-colon). Detail in
`references/classic-cl-te-te-cl-te-te.md`.

**Body-ignored and HTTP/2:** CL.0, H2.0, HTTP/2-downgrade (H2.CL / H2.TE / CRLF header injection),
connection-state / connection-locked CL.TE, client-side desync (victim-browser poisoning), pause-based
desync. Detail in `references/cl0-http2-and-client-side-desync.md`.

**Detection:** timing (make the back-end block), single-connection confirm with a harmless prefix,
pipelining-vs-smuggling disambiguation; tooling (Burp Repeater single-connection, HTTP Request Smuggler
extension, Turbo Intruder, single-packet). Detail in `references/detection-and-confirmation.md`.

**Impacts:** bypass front-end security controls (reach /admin), bypass client-cert auth
(X-SSL-CLIENT-CN), reveal front-end rewriting, capture other users' requests (session tokens -> mass
ATO), reflected XSS without interaction, on-site -> open redirect -> malicious JS, web cache poisoning,
web cache deception; client-side variants reach single-server/unreachable sites. Detail in
`references/impacts-and-reporting.md`.

## 5. Common false positives

- **HTTP/1.1 pipelining mistaken for a desync.** A reused connection can show one response "bleeding" into
  the next because of pipelining, not a genuine server-side desync. Confirm with clean-vs-dirty probes and
  that the effect survives the front-end (the classic trap). PortSwigger/HackTricks both warn about this.
- **A timing delay from something else.** Network jitter, rate limiting, or a slow endpoint can mimic the
  detection delay. Repeat, compare against a control request, and require the single-connection
  confirmation before claiming a desync.
- **HTTP/2 end-to-end target.** If the whole chain is HTTP/2 (no downgrade), classic smuggling is not
  possible; do not report CL/TE findings there.
- **A follow-up change that is just caching/load-balancing.** The follow-up landed on a different back-end
  or a cached response. Confirm the prefix caused the change on the same connection.
- **Self-only effect.** You desynced your own connection but nothing reaches another user or a shared
  cache; for most impacts you must show it affects the next request/user (and for client-side desync, a
  victim-browser PoC).
- **Connection-locked behavior misread.** Some desyncs only appear on a reused connection; the absence on
  a fresh connection is not disproof. Test both.

## 6. Reporting

Lead with the **desync class** (CL.TE / TE.CL / TE.TE / CL.0 / H2.0 / HTTP/2-downgrade / client-side) and
the **impact** (control bypass to a restricted endpoint, a captured victim session token, a poisoned cache
entry, a deceived-cache data theft, no-interaction XSS, open redirect). Show the exact raw request(s) with
byte-accurate `Content-Length`/chunk framing, how they were sent (single reused connection / HTTP version
/ Burp settings), the timing evidence, and the follow-up response proving the smuggled prefix took effect
(ideally against your own control request). For capture/cache impacts, describe the effect on other users
abstractly and demonstrate it only within the authorized test, never against real users. State severity as
front-end-control bypass / mass session theft / persistent cache poisoning, not "header parsing quirk".
Give the fix: use HTTP/2 end-to-end and disable HTTP downgrading; if downgrading, validate the rewritten
HTTP/1.1 request (reject newlines in headers, colons in header names, spaces in the method); front-end
normalizes and back-end rejects+closes on any still-ambiguous request; never assume a request has no body
(CL.0/client-side); discard the connection on server errors. Detail in `references/impacts-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (7 sources, 7 extracted notes) with links.

## 8. Evaluation status (Burp-gated)

The eval is PENDING-BURP. Every PortSwigger request-smuggling lab requires sending raw, intentionally
malformed HTTP/1 requests (conflicting/obfuscated CL/TE, exact byte counts, no auto Content-Length) over a
single reused connection, or the HTTP/2-downgrade / single-packet primitives. Browser fetch/XHR cannot
emit those or control connection reuse, and curl cannot reliably hold the ambiguous framing plus a
pipelined follow-up on one socket the way the labs need. These need Burp Repeater ("Update Content-Length"
off, "send group in sequence (single connection)"), the HTTP Request Smuggler extension, or Turbo
Intruder. Burp was not running when this skill was built, so the labs were not driven. This is a
documented tooling wall (the pilot already flagged Request Smuggling as Burp-gated), not a skill defect;
the methodology here maps 1:1 onto the lab ladder in `evals/http-request-smuggling/README.md`.
