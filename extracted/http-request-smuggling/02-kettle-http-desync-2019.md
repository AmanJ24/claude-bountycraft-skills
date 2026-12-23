# Extraction: Kettle - HTTP Desync Attacks: Request Smuggling Reborn (2019, foundational)

- Vuln type / sub-variant: The foundational modern reframing of request smuggling as "desync", with a repeatable methodology (Detect -> Confirm -> Explore -> Exploit -> Store -> Attack) and reliable detection.
- Target type: front-end/back-end chains (CDNs, load balancers, reverse proxies) reusing back-end connections.
- Recon signal: look for CL/TE handling differences across the chain; CDN/proxy fronting.
- Root cause: CL/TE desync as in the topic, but the paper's contribution is making detection RELIABLE and the impact concrete.
- Methodology (the key contribution):
  - DETECT via TIMING: send a request that, if a desync exists, makes the back-end wait for more bytes (e.g. a TE.CL/CL.TE probe where the smuggled chunk length forces the server to block), producing a measurable delay. A time delay on the attack request (not follow-up) indicates the vulnerability without poisoning other users.
  - CONFIRM: send the attack request then a normal follow-up on the same connection; a changed/abnormal response to the follow-up (e.g. 404, or your prefix reflected) confirms the desync affected the next request. Use a harmless prefix first.
  - EXPLORE: map what the smuggled request can reach and how the front-end rewrites requests.
  - EXPLOIT/STORE/ATTACK: escalate.
- Bypasses used: TE obfuscation; chunk-size tricks.
- Impact / case studies: bypass front-end controls, capture victims' requests (session cookies), upgrade reflected XSS to no-interaction, "grasping the DOM", CDN chaining, web cache poisoning, web cache deception++, and a real PayPal login-page compromise worth a large bounty.
- Bounty: PayPal and others (Kettle's disclosed findings; among the highest-impact web bugs).
- One-line lesson: smuggling is reliably DETECTABLE via timing (make the back-end block waiting for bytes), then CONFIRMED with a harmless prefix + follow-up; only then escalate - and the impact (cache poisoning, request capture, mass session theft) is critical.
- Prevention: normalize/reject ambiguous requests; HTTP/2 end-to-end.
- Source: PortSwigger Research (James Kettle), HTTP Desync Attacks: Request Smuggling Reborn. https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn
