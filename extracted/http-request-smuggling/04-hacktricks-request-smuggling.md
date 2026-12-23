# Extraction: HackTricks - HTTP Request Smuggling / Desync (full catalogue)

- Vuln type / sub-variant: The widest practical catalogue: CL.TE/TE.CL/TE.TE/CL.0 basics, timing-based detection, Expect:100-continue tricks, CRLF-powered request splitting/desync in HTTP/2, pipelining-vs-smuggling disambiguation, escalation patterns, and tooling/workflow.
- Target type: any front/back-end chain or HTTP/2-downgrading stack.
- Recon signal: visible-vs-hidden request handling; proxy particularities.
- Techniques (distinct/practical):
  - Timing detection: CL.TE - send a request whose front-end CL includes bytes that the back-end (TE) treats as an incomplete chunk, so the back-end blocks -> delay. TE.CL - the mirror. A delayed RESPONSE to the probe (not the follow-up) signals the desync, non-destructively.
  - Expect: 100-continue header as a desync/detection aid.
  - CRLF-powered request splitting and desync (especially HTTP/2): inject CRLF / header bytes into an HTTP/2 pseudo-header or header value that, on downgrade to HTTP/1, splits into a smuggled request (H2.CL, H2.TE, h2 header injection). Locate a rewritten upstream header; escalate.
  - Distinguishing HTTP/1.1 pipelining artifacts vs genuine smuggling: a reused connection can show cross-request effects that are just pipelining, not a real desync; use clean-vs-dirty probes and single-connection grouping to confirm a true server-side desync.
  - Generic cross-request contamination detection; protocol-ruler transformation detection.
  - Burp AT (Burp + the HTTP Request Smuggler extension / Turbo Intruder) workflow for header-injection findings.
- Bypasses used: TE obfuscations, HTTP/2 CRLF injection, connection reuse.
- Impact: as in the PS exploiting page - control bypass, request capture, cache poisoning/deception, XSS, open redirect, plus HTTP/2-specific header injection.
- Bounty: n/a (reference, many real cases linked).
- One-line lesson: detect reliably with TIMING (make a server block waiting for bytes) and confirm with single-connection clean/dirty probes, distinguishing real desync from mere pipelining; in HTTP/2, look for CRLF/header injection that splits on downgrade.
- Tooling: Burp Repeater (single-connection send group, Update-Content-Length off), HTTP Request Smuggler extension, Turbo Intruder, the single-packet primitive.
- Source: HackTricks, HTTP Request Smuggling / HTTP Desync Attack. https://hacktricks.wiki/en/pentesting-web/http-request-smuggling/index.html
