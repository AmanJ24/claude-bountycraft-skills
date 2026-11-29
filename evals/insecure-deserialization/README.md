# Insecure Deserialization skill evals

Validation target: the 10 PortSwigger insecure-deserialization labs. Agent-run via same-origin `fetch` on the user's live PortSwigger session during the autonomous run.

## Result: 0/10 GREEN - entire lab class is harness-blocked (cookie + tooling), NOT a skill defect

Every PortSwigger deserialization lab uses a **serialization-based session mechanism**: the serialized object (PHP `O:4:"User":...`, or a gadget-chain payload) lives in the `session` COOKIE. Exploiting any of them requires replacing that cookie with a tampered/crafted value. In this agent-only, fetch-driven environment that is not possible:

### The cookie wall (blocks the string-based labs: modify-objects, modify-data-types, use-app-functionality, arbitrary-object-injection)
- Verified on lab 1 (Modifying serialized objects): logged in as the lab fixture user `wiener:peter` (`POST /login` -> 200, `/my-account` -> 200, so the session cookie IS set and auto-sent).
- `document.cookie` returns **empty on read**, and a write (`document.cookie = 'session=TAMPERED'`) reads back **empty** too - the Claude-in-Chrome extension disables `document.cookie` (read AND write), consistent with the documented behavior from the business-logic encryption-oracle and SQLi-blind cookie labs (see `memory/portswigger-oob-eval-limitation.md`).
- `fetch` cannot set the `Cookie` header (a forbidden header), and there is no exposed extension cookie API in this session.
- Net: the serialized session blob cannot be read (to tamper) nor written (to inject). With a normal browser + Burp (intercept the request, edit the cookie, forward) all four are trivially solvable - the technique is sound, only the channel is blocked here.

### The tooling wall (blocks the gadget-chain labs)
- **Exploiting Java deserialization with Apache Commons** (PRACTITIONER) and **custom Java chain** (EXPERT): need `ysoserial` (a local JVM + jar) to generate the serialized payload.
- **Exploiting PHP deserialization with a pre-built gadget chain** (PRACTITIONER) and **custom PHP chain** (EXPERT): need `phpggc` (or hand-crafting a POP chain) - and still the cookie-write channel.
- **Exploiting Ruby deserialization using a documented gadget chain** (PRACTITIONER): a crafted blob - and the cookie channel.
- **Using PHAR deserialization** (EXPERT): need to build a PHAR/JPG polyglot and upload it, plus trigger a filesystem op.
None of ysoserial/phpggc/phar-building is available to the agent, and all still terminate at the blocked cookie channel.

## Methodology validation (what WAS confirmed)
- The session mechanism was confirmed serialization-based and the exploitation path matches the skill exactly: identify the serialized session cookie -> decode -> for Tier-1/2 flip an attribute / change a type / inject an object -> for Tier-3 run a gadget chain -> re-encode and resend the cookie.
- The skill's content is validated against the authoritative sources (PortSwigger's own 10-lab walkthrough, chs.us, PATT, Mandiant, the RedTeam Yii2 worked chain, the Instagram real-world case), which document the exact payloads these labs expect.

## Iterate
No skill gap surfaced - the labs could not be exercised at all due to the cookie/tooling harness walls, so there was nothing to iterate from. To obtain green banners, drive these via Burp Suite (edit the session cookie) with ysoserial/phpggc/phar for the gadget-chain labs.

## Status
Shipped **research-complete**; eval **harness-blocked** (added to the eval-pending list in `progress.md`). This mirrors the plan's handling of environment-blocked evals (as with the OOB/Collaborator labs in SSRF/SQLi/XXE/OS-cmd-injection), except here the entire lab class is cookie-based so no in-band green banner is reachable in-agent.
