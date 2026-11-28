# Extracted: H1 #710654 DoD PeopleSoft XXE->RCE (CVE-2017-3548)
Source: 17-h1-dod-peoplesoft-xxe-rce.md | https://hackerone.com/reports/710654

- Vuln type / sub-variant: XXE -> SSRF to localhost admin service -> remote service deploy -> RCE (known-product CVE).
- Target type: Oracle PeopleSoft Integration Broker; POST /PSIGW/PeopleSoftServiceListeningConnector (application/xml); internal Apache Axis AdminService bound to localhost:80.
- Recon signal: product fingerprint = PeopleSoft -> pull CVE-2017-3548 PoC; endpoint accepts XML.
- Root cause: XML parser resolves external SYSTEM/PUBLIC DTD identifiers -> SSRF to localhost-only /pspc/services/AdminService.
- Exploitation steps: DOCTYPE PUBLIC with SYSTEM URL = `http://localhost:80/pspc/services/AdminService?method=<url-encoded Axis wsdd deployment>` creating service `h1testservice` (provider java:RPC, className org.apache.pluto.portalImpl.Deploy, allowedMethods *) -> new service appears at /pspc/services/h1testservice -> arbitrary Axis service deploy = RCE.
- Bypasses: PUBLIC-form external id (not just SYSTEM); URL-encode the whole Axis descriptor into the method param.
- Impact: RCE + internal network access. High severity.
- Bounty: hidden (DoD VDP).
- Lesson: XXE's SSRF reaches localhost-bound admin interfaces "firewalled" from outside; a DOCTYPE SYSTEM/PUBLIC URL can carry a full URL-encoded attack against an internal service, not just file read; fingerprint known products and reuse their XXE CVE PoCs.
