# Extraction: Kettle - Browser-Powered Desync Attacks (2022)

- Vuln type / sub-variant: Desync without CL/TE conflict: connection-state attacks, CL.0, H2.0, client-side desync (CSD), and pause-based desync. The big shift: browser-compatible requests (normal Content-Length) can desync, enabling CLIENT-SIDE attacks that poison a victim's own browser connection and reach single-server / otherwise-unreachable sites.
- Target type: single-server sites (not just chains), sites behind connection-reusing infrastructure, HTTP/2-downgrading front-ends.
- Recon signal: endpoints not expecting POST (static files, server-level redirects) that ignore the body; connection-locked behavior; HTTP/2 front-ends.
- Root cause: "never assume a request has no body" - some servers ignore Content-Length (treat as 0) or hold the connection in a weird state.
- Techniques:
  - Connection-state attacks + connection-locked CL.TE: a desync only visible when requests share one connection; detect by sending the probe on a reused connection.
  - CL.0: back-end ignores Content-Length (effectively 0) while front-end honors it -> desync using a perfectly normal CL header. Probe: POST with a partial request in the body + normal follow-up on the same keep-alive connection; a 404 on the follow-up confirms. Prime targets: endpoints not expecting POST (static, redirects).
  - H2.0: the HTTP/2-downgrade equivalent (back-end ignores the downgraded request's CL); demonstrated on amazon.com.
  - CLIENT-SIDE DESYNC (CSD): a browser-issued request (fetch with a body) poisons the victim's own connection to the site; the next request the browser makes on that connection is prefixed by the attacker's smuggled request. No front-end needed; works against single-server sites and lets you attack sites you can't reach directly (via the victim's browser). Methodology + case studies.
  - PAUSE-BASED DESYNC: exploit servers that start processing before the full request arrives; pause mid-request so timing splits the request across the chain (server-side and MITM-powered variants).
- Bypasses used: browser-compatible framing (no TE); connection reuse; HTTP/2 downgrade.
- Impact: everything classic smuggling does, PLUS client-side (0-click victim-browser poisoning), reaching single-server and unreachable sites; big bounties (the paper's "Where are the bounties?" section).
- Bounty: multiple large disclosed findings (amazon H2.0, etc.).
- One-line lesson: you don't need a CL/TE conflict - a normal-looking request can desync when a server ignores the body (CL.0/H2.0) or on a reused connection, and the CLIENT-SIDE variant turns the victim's own browser into the smuggling vector.
- Prevention: never assume no body; HTTP/2 end-to-end; reject ambiguous; close connections on error.
- Source: PortSwigger Research (James Kettle), Browser-Powered Desync Attacks. https://portswigger.net/research/browser-powered-desync-attacks
