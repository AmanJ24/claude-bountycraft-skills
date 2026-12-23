# Detecting and confirming a desync (safely), and tooling

Detection must come BEFORE exploitation, because a careless smuggle poisons real users. Kettle's
Detect -> Confirm -> Explore -> Exploit methodology, timing-first.

## Step 1: Detect with TIMING (non-destructive)
Send a probe that, if the desync exists, makes the back-end BLOCK waiting for bytes that never arrive,
producing a delay on YOUR request (no victim affected):
- CL.TE timing probe: declare a chunked body whose chunk never terminates, with a Content-Length that
  stops the front-end early, so the back-end waits for more chunk bytes -> delay.
  ```
  POST / HTTP/1.1
  Host: ...
  Transfer-Encoding: chunked
  Content-Length: 4

  1
  A
  X
  ```
  (back-end on TE waits for the next chunk).
- TE.CL timing probe: an oversized chunk size so one side waits. The mirror of the above.
A clear delay on the probe response (vs a control request) indicates a desync, WITHOUT poisoning anyone.
HackTricks documents the exact CL.TE/TE.CL timing probes.

## Step 2: Confirm with a harmless prefix on ONE connection
Send the attack request then a NORMAL follow-up on the SAME connection and look for the follow-up being
affected by a harmless smuggled prefix:
- Smuggle `GET /hopefully404 HTTP/1.1\r\nFoo: x` and check the follow-up gets a 404.
- Or smuggle a prefix that reflects into the follow-up's response.
Burp: put the two requests in a group and use "Send group in sequence (single connection)"; set
`Connection: keep-alive`. Use a harmless prefix (a 404 probe), not a destructive one, during confirmation.

## Step 3: Distinguish real desync from HTTP/1.1 pipelining
A reused connection can show cross-request effects that are just PIPELINING (the client sent two requests
and the server answered both), not a server-side desync. To tell them apart:
- Clean vs dirty probes: a "clean" request that should NOT cause contamination vs a "dirty" one that
  should; only a real desync makes the dirty probe affect an independent follow-up.
- Confirm the effect survives the FRONT-END (a real desync fools the front-end; pipelining does not).
- Protocol-ruler transformation detection / generic cross-request contamination checks (HackTricks).
This is the most common false positive - always rule out pipelining.

## Step 4: Explore / reveal front-end rewriting
Use the reflect-a-parameter trick (see impacts) to learn which headers the front-end adds (X-Forwarded-*,
X-SSL-CLIENT-CN, user id), then include them in your smuggled request so the back-end processes it
normally.

## Tooling (why Burp is required)
- Burp Repeater: turn OFF "Update Content-Length"; use "Send group in sequence (single connection)";
  switch HTTP version (Inspector > Request attributes) to test HTTP/1 vs HTTP/2 downgrade.
- HTTP Request Smuggler (Burp extension): automates CL/TE/CL.0 probing and the single-connection sends.
- Turbo Intruder: scripted raw requests + the single-packet attack / precise timing.
- These exist because browsers/fetch cannot emit malformed HTTP/1 or control connection reuse, and curl
  cannot reliably hold the ambiguous CL/TE framing plus a pipelined follow-up on one socket the way the
  labs need. This is why the eval is Burp-gated.

## Discipline
Timing-detect first (no victim impact), confirm with a harmless prefix on one connection, rule out
pipelining, and only then exploit - and only on an authorized target, never capturing real users'
requests or poisoning a shared cache outside the test.
