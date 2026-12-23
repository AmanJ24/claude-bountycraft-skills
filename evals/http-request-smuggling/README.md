# HTTP Request Smuggling skill - eval status: PENDING-BURP

Date: 2026-12-24. Result: NOT DRIVEN this session - eval is Burp-gated and Burp is not running.

## Why this eval is Burp-gated (not a skill defect)
Every PortSwigger request-smuggling lab requires sending RAW, intentionally malformed HTTP/1 requests and
controlling connection reuse:
- Conflicting/obfuscated `Content-Length` + `Transfer-Encoding` headers with byte-accurate chunk framing,
  and NO automatic Content-Length rewriting.
- Sending an attack request plus a follow-up over a SINGLE reused TCP connection ("send group in sequence
  (single connection)").
- Or the HTTP/2-downgrade and single-packet primitives.

The agent's available drivers cannot do this:
- Browser `fetch`/XHR cannot emit malformed HTTP/1, cannot set `Content-Length`/`Transfer-Encoding`/
  `Connection` freely, and cannot control connection reuse or send a pipelined follow-up on one socket.
- `curl` cannot reliably hold the ambiguous CL/TE framing plus a pipelined follow-up on one connection the
  way the labs need, and auto-manages Content-Length.

The required tools are Burp Repeater (with "Update Content-Length" off and single-connection send), the
HTTP Request Smuggler Burp extension, or Turbo Intruder. The project's `burp` MCP server is configured but
was DOWN this session (`ECONNREFUSED`), and Burp Suite was not running. The pilot/Queue-1 notes already
flagged Request Smuggling as Burp-gated. So this skill ships RESEARCH-COMPLETE with the eval PENDING-BURP.

## How to run the eval when Burp is available
Start Burp Suite with the MCP extension (or drive Repeater/Turbo Intruder manually). The skill's
methodology maps 1:1 onto the PortSwigger lab ladder:

| Lab | Tier | Skill reference |
|---|---|---|
| basic CL.TE | PRACTITIONER | classic-cl-te-te-cl-te-te.md (CL.TE) |
| basic TE.CL | PRACTITIONER | classic-cl-te-te-cl-te-te.md (TE.CL; Update-CL off, trailing CRLF) |
| obfuscating the TE header | PRACTITIONER | classic-cl-te-te-cl-te-te.md (TE.TE obfuscations) |
| CL.0 request smuggling | PRACTITIONER | cl0-http2-and-client-side-desync.md (CL.0 probe + single connection) |
| bypass front-end controls (CL.TE / TE.CL) | PRACTITIONER | impacts-and-reporting.md (control bypass) |
| reveal front-end request rewriting | PRACTITIONER | impacts-and-reporting.md (reflect-param trick) |
| capture other users' requests | PRACTITIONER | impacts-and-reporting.md (oversized CL capture) |
| deliver reflected XSS | PRACTITIONER | impacts-and-reporting.md (no-interaction XSS) |
| web cache poisoning | EXPERT | impacts-and-reporting.md + web-cache-poisoning skill |
| web cache deception | EXPERT | impacts-and-reporting.md |
| advanced HTTP/2 downgrade + client-side desync | EXPERT | cl0-http2-and-client-side-desync.md |

Procedure per lab: switch Repeater to the right HTTP version; detect with the timing probe (no victim
impact); confirm on a single connection with a harmless `GET /hopefully404` prefix (rule out pipelining);
then run the impact PoC against the lab only.

## Recommendation
Retro-validate this skill (and the other Burp-gated pilot evals: Insecure Deser, blind SQLi, Race
single-packet, SSRF/XXE/OS-cmd OOB, the GraphQL CSRF + OAuth victim-delivery labs that failed this
session) in one Burp session, as the Queue 2 plan notes.
