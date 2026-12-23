# Extraction: Jayesh Kunwal - HTTP Request Smuggling: From Basics to Bounty (REAL/practical)

- Vuln type / sub-variant: A practitioner's end-to-end guide: how front/back-end architecture creates HRS, how to detect the attack SURFACE, and how to craft payloads toward a bounty.
- Target type: apps behind reverse proxies / load balancers / CDNs / cloud platforms reusing a single back-end connection for multiple requests.
- Recon signal (attack-surface detection, the useful part):
  - Presence of reverse proxies / load balancers (the precondition - two servers that can disagree).
  - Multiple requests handled over a single connection (keep-alive / connection reuse).
  - Inconsistent request handling across the chain.
  - Use of Transfer-Encoding or Content-Length headers.
  - PROXY-SPECIFIC HEADERS in responses that reveal a front-end: Via, X-Forwarded-For/Host/Proto, X-Cache, X-Amz-Cf-Id (CloudFront), Server: cloudflare, X-Served-By, Fastly, Akamai, etc.
  - Apps on cloud platforms (CDN-fronted).
  - High-risk targets: login/auth endpoints, admin panels, anything behind a CDN/WAF where front-end controls are enforced.
- Root cause: CL/TE (and CL.0) disagreement across the chain, as elsewhere.
- Exploitation steps: craft the CL.TE / TE.CL payload (exact byte counts, chunked framing), send on a reused connection, confirm the smuggled prefix affects the follow-up, then escalate to control bypass / request capture / cache attacks.
- Bypasses used: TE obfuscation; careful Content-Length tuning.
- Impact: real-world bounty-worthy - bypass front-end auth/WAF, capture sessions, cache poisoning.
- Bounty: framed as "to bounty" (real-world oriented; the method that finds payable HRS).
- One-line lesson: the FIRST step is confirming the architecture (a proxy/CDN front-end over a connection-reusing back-end, visible via Via/X-Cache/X-Forwarded/cloud headers); without that chain there is no smuggling. Then CL.TE/TE.CL/CL.0 + timing detection + single-connection confirmation, then escalate.
- Prevention: as standard (HTTP/2 end-to-end, normalize/reject ambiguous).
- Source: Jayesh Kunwal, HTTP Request Smuggling: From Basics to Bounty. https://medium.com/@jayeshkunwal/http-request-smuggling-from-basics-to-bounty-4a799f2e18c2
