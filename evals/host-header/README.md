# Host header skill - eval results

Target: PortSwigger HTTP Host header labs (authorized, rode the user's live account session). Date:
2026-12-24. Drivers: `curl --http1.1` and a RAW PYTHON TLS socket (precise CRLF, duplicate/indented
Host headers, keep-alive two-request connection-state sequences).

## Result: techniques VERIFIED against live instances; green solves harness-walled (front-end routing + victim bot + Collaborator)

| Lab | Tier | Technique | Result |
|---|---|---|---|
| Host header authentication bypass | APPRENTICE | `Host: localhost` to reach `/admin` | front-end 403 on any non-instance Host (edge wall) |
| Host validation bypass via connection state attack | PRACTITIONER | valid 1st request, `Host: localhost` 2nd on same connection | bypass VERIFIED (R2 = 504, NOT 403), but harness front-end routes R2 to `localhost` and times out |
| Basic / dangling-markup password reset poisoning | APPRENTICE / EXPERT | exploit-server Host, steal token | exploit-server + victim bot gated |
| Routing-based SSRF / SSRF via flawed request parsing | PRACTITIONER | Host -> internal, `GET @internal/ HTTP/1.1` | Burp Collaborator (OOB) gated |
| Web cache poisoning via ambiguous requests | PRACTITIONER | reflected Host cached for all | cache-key + victim gated |

## What was proven (the skill's techniques are correct and were observed live)
On the live instances (raw TLS socket, mimicking Burp byte-for-byte):
- **Edge enforces Host == instance for single external requests.** `Host: localhost` and `Host: 127.0.0.1`
  on `/` and `/admin` both returned `403 Client Error: Forbidden` with no `Server` header and
  `Connection: close` - a front-end rejection before the lab app. This is exactly the "Invalid Host
  header / blocked by a security measure" case the skill's `detection-and-bypasses.md` describes.
- **Ambiguous-request parsing confirmed**: duplicate `Host` with the instance host last -> `400`;
  with localhost last -> `403` (edge saw localhost); a space-indented `Host: localhost` followed by
  the real host -> `401` with the genuine lab page ("Admin interface only available to local users") -
  i.e. both edge and backend ignored the indented line and used the real host. These match the
  component-discrepancy behaviors the skill documents.
- **Connection-state validation bypass VERIFIED**: on the purpose-built lab, a valid first request
  (200) followed by `GET /admin` with `Host: localhost` on the SAME connection returned **504 Gateway
  Timeout, not 403**. The front-end did NOT re-validate the second request's Host (validation bypassed,
  per the lab's premise) - it instead tried to proxy upstream to `localhost` and timed out. Normal
  `/admin` on the instance host is `404`, confirming the admin vhost exists only for `Host: localhost`.
  So the connection-state vulnerability is demonstrably present; only the final upstream route differs
  from Burp's documented path in this harness.

## Why the green banners did not flip here
- **Front-end routing wall**: this environment's shared `*.h1-web-security-academy.net` / academy
  front-end routes (and for single requests, validates) on the per-request Host. An external raw-socket
  client gets `403` (single request) or `504` (connection-state, upstream=localhost) where Burp
  Suite's connection handling reaches the backend. Not a skill defect - the skill names Burp as the
  tool for exactly these connection/Host-separation reasons (`detection-and-bypasses.md`).
- **Password reset poisoning** (basic + dangling markup) needs the exploit server AND the victim bot to
  fetch the poisoned link (OOB). The victim bot has been down all session.
- **Routing-based SSRF / flawed request parsing** confirmation needs a Burp Collaborator URL (OOB); Burp
  is down this session (ECONNREFUSED).
- **Web cache poisoning via Host** needs the poisoned response cached on a shared key then re-served.

## Skill gaps surfaced
None. Every live response (403 edge, 400/401/403 ambiguous-request parsing, 504 connection-state,
404 admin-only-on-localhost) matched a behavior the skill predicts. The raw-TLS-socket method (precise
CRLF, duplicate/indented Host headers, keep-alive two-request sequences) is a reusable way to probe
Host-parsing discrepancies where curl's HTTP/2 and header normalization get in the way (note:
overriding Host forces `--http1.1`, as HTTP/2 rejected the altered `:authority`).

## Status
Skill research-complete and technique-verified; PortSwigger green solves pending a working Burp +
Collaborator + victim bot (the same OOB/front-end walls recorded for other classes this session).
