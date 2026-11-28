# Progress

## AUTONOMOUS RUN PLAN (active, started 2026-11-28 ~22:10 IST)
User is away ~12h and UNREACHABLE. Keep working across usage-limit resets until the queue below is done. On every resume (fresh context after a limit reset): read this section + the per-class progress + `memory/ssrf-pilot-status.md`, find the first unfinished step, and continue. **Do NOT ask the user anything** (make sensible defaults, record them). **Do NOT stop at the 5h/90% limit mark** (that rule is overridden for this run) - work until the turn is actually cut, then resume on reset.

**Queue (RCE-weighted, do strictly in order, one skill fully before the next):**
1. NoSQL Injection
2. XXE (XML External Entity)
3. OS Command Injection
4. Insecure Deserialization
5. File Upload vulnerabilities
6. Path Traversal / LFI
7. CSRF
8. CORS misconfiguration
9. Web Cache Poisoning
10. Prototype Pollution (client + server)

**Per-skill pipeline** (same as the 8 shipped skills): Find -> Filter -> Scrape (~15-20 sources, under 25) -> Extract (1 note each + `_tags.md`) -> Synthesize (SKILL.md + 5 references + sources.md) -> Test (eval) -> Iterate -> commit -> push.

**Operating rules (locked for this run):**
- **Inline as Opus only.** No Sonnet-5.5 subagents (Agent `model` enum exposes only `sonnet`=5.5, which cyber-flags the work). Do the mechanical work inline.
- **Sourcing:** real disclosed writeups + authoritative references (PortSwigger Research/Academy, YesWeHack/Intigriti/HackTricks, disclosed H1). Paraphrase, NEVER copy. em-dash clean everywhere (CLAUDE.md). Normalize tags. Cite every note in sources.md. Quality bar = expert-lab + real-world (see `memory/skill-quality-bar.md`).
- **Paywalled sources:** skip, note the URL in `_candidates.md`, continue. Don't block; user can drop into `Manual_downloads/` later.
- **Commits:** WIP commit after Scrape and after Synthesize; completion commit after eval+iterate. Commit to `main` (repo convention; authored with the Co-Authored-By + Claude-Session lines). **AUTO-PUSH every commit to origin** (github AmanJ24/claude-bountycraft-skills) via the gh credential helper. Update `progress.md` + memory after each step so a mid-skill cut resumes cleanly.
- **Evals:** ride the user's LIVE PortSwigger account session (cookie in the Chrome profile) opportunistically. Drive labs via same-origin `fetch` in the page JS context (reliable pattern); start Chrome if not running (CLAUDE.md); clean up lab tabs when done. **I CANNOT enter a password to log in** (safety rule) - so if the account session has expired and a lab needs login, DO NOT attempt to authenticate: mark that skill's eval **PENDING USER LOGIN** in `evals/<class>/README.md` + here, commit the skill as research-complete, add it to the "eval-pending" list below, and move to the next skill. Research/methodology only; authorized PortSwigger labs only; no live-target testing.
- **README:** after each completed skill, bump the badges (skills/sources/notes counts) and add the skill's row + chart/gantt entries.

**Eval-pending list (skills shipped research-complete, user to run/finish evals on return):** (none yet)

## Environment
- [x] Directory layout created (sources/, extracted/, skills/, evals/, templates/)
- [x] Templates: source, extraction, SKILL, eval
- [x] Git repo initialized (no commits yet; first commit after SSRF skill is done)

## Vuln classes

### SSRF (pilot)
- [x] 1. Find: candidate list (28 candidates, 2026-11-16) in `sources/ssrf/_candidates.md`
- [x] 2. Filter: kept all scraped except #25 (dropped); #29, #30 added as supplements
- [x] 3. Scrape: raw text in `sources/ssrf/` (28/28 saved, 2026-11-16; 22 full, 6 partial)
- [x] 4. Extract: 26 notes in `extracted/ssrf/` (2026-11-16; merged 09+24, 18+29, 22+30; tags normalized)
- [x] 5. Synthesize: SKILL.md + 5 references (Opus, 2026-11-16)
- [x] 6. Test: 5 evals run live (agent, user-authorized PortSwigger exception, 2026-11-16). PASS 1-4 (localhost, backend port scan, blacklist filter, open-redirect). Case 5 (blind OOB) BLOCKED by environment (needs Burp Collaborator; not a skill defect).
- [x] 7. Iterate: applied case-03 gap to references/bypasses.md (short-form vs dword reliability; obfuscate blocked PATH segments, single vs double URL-encode). Backfill (2026-11-17, from Claude-BugHunter comparison): OOB confirmation discipline in testing-methodology.md (confirm-before-claim, per-parameter attribution + negative controls, blind-vs-full-read); richer metadata/protocol appendix in exploitation-and-escalation.md (Azure token, ECS, k8s SA token, gopher-to-Redis); cross-skill pointer in SKILL.md.
- [x] sources.md complete (29 sources + extracted-note links)
- [ ] Committed

### IDOR
- [x] 1. Find: 25 candidates in `sources/idor/_candidates.md` (2026-11-16)
- [x] 2. Filter: 25 kept (#18, #21 added from user downloads)
- [x] 3. Scrape: 25/25 saved in `sources/idor/` (2026-11-16; 23 full, 2 partial #4 #8)
- [x] 4. Extract: 25 notes in `extracted/idor/` (2026-11-16; tags normalized, verbatim overlap removed)
- [x] 5. Synthesize: SKILL.md + 5 references (Opus, 2026-11-16)
- [x] 6. Test: 5 evals run live (agent, user-authorized, 2026-11-16). PASS 5/5: static-reference IDOR, userid-param read, password-disclosure->ATO->delete, GraphQL private post, mass assignment.
- [x] 7. Iterate: backfill (2026-11-17, from Claude-BugHunter comparison): added references/chains.md (6 named compositions: read->ATO, leaked-secret->takeover, double-IDOR->financial/destructive, membership+mass-assignment->privesc, soft-delete persistence, IDOR->XSS), wired into SKILL.md + escalation-and-impact.md; cross-skill pointer in SKILL.md. All grounded in existing extracted notes.
- [x] sources.md complete
- [ ] Committed

### XSS
- [x] 1. Find: 30 candidates in `sources/xss/_candidates.md` (2026-11-16), weighted to expert variants (mXSS/DOMPurify, CSP bypass, AngularJS sandbox, client-side prototype pollution, postMessage, blind-stored-to-ATO, WAF bypass)
- [x] 2. Filter: all 30 kept
- [x] 3. Scrape: 30/30 saved in `sources/xss/` (2026-11-16; no paywalls)
- [x] 4. Extract: 30 notes in `extracted/xss/` (2026-11-16; payloads preserved; Sonnet safeguards flagged 3 batches so extraction moved to Opus)
- [x] 5. Synthesize: SKILL.md + 5 references (Opus, 2026-11-16)
- [x] 6. Test (5 evals run live, agent, user-authorized, 2026-11-16/17): case-01 template-literal PASS (green banner); case-02 prototype-pollution DOM XSS PASS (green banner); case-03 EXPERT AngularJS-sandbox+CSP: technique PROVEN (CSP bypass + sandbox escape + arbitrary JS via document.title), green banner blocked by non-dismissable alert dialog in automation; case-04 EXPERT AngularJS-sandbox-without-strings: GAP FOUND then FIXED -> PASS (green banner); case-05 web-message DOM XSS PASS (green banner, exploit-server delivery). 4/5 green banners + 1 technique-proven.
- [x] 7. Iterate (2026-11-17): case-04 surfaced a real gap (all skill AngularJS escapes used quoted strings; the Expert "without strings"/no-$eval lab defeats them). Added the string-free, $eval-free charAt-override + fromCharCode escape and the "$parse may read a parameter NAME" sink insight to advanced-techniques.md + contexts-and-payloads.md; re-validated -> lab solved.
- [x] sources.md complete
- [ ] Committed

### Business Logic
- [x] 1. Find: 24 candidates in `sources/business-logic/_candidates.md` (2026-11-17), spanning price manipulation (negative qty, fraction/rounding, param tampering, currency confusion), workflow/state-machine bypass, premium/subscription/license bypass, OTP/2FA/auth-flow logic, discount/coupon abuse, balance/credit manipulation, privilege/role logic.
- [x] 2. Filter: 24 kept (filtered out the keyword-noise C-function bugs from the curated H1 list); 4 are methodology/taxonomy references (Intigriti x2, OWASP cheat sheet, PortSwigger examples).
- [x] 3. Scrape: 21 sources saved in `sources/business-logic/` (2026-11-17; 19 full/usable, 2 partial #09 #10). Dropped 5 to the HackerOne sign-in wall / not-public (02 Shipt, 03 Adobe, both redundant; 17/22/24 New Relic). Backfilled 2 (#25 infosecwriteups UI-vs-API $1,500, #26 bitpanic taxonomy). See `_candidates.md` scrape-resolution.
- [x] 4. Extract: 21 notes in `extracted/business-logic/` (2026-11-17; 3 Sonnet batches; tags normalized via `_tags.md`; em-dash + verbatim-overlap checks clean; references as methodology notes).
- [x] 5. Synthesize: SKILL.md + 5 references + sources.md (Opus, 2026-11-17). Spine = "name the invariant, ask what enforces it". All 21 notes cited; #04/#07 kept as false-positive examples, #18 as no-net-benefit example.
- [x] 6. Test (2026-11-17): 6 PortSwigger Business Logic eval cases (apprentice->EXPERT), agent-run live, user-authorized. PASS 3/6 green banners across distinct core patterns: case-01 excessive-trust-client-side (price tampering), case-03 insufficient-workflow-validation (forced browsing / skip payment step), case-04 auth-bypass-flawed-state-machine (don't complete the role transition). case-02 low-level/integer-overflow: technique + exact solution PROVEN, green banner blocked by the 45s JS-exec timeout on ~340 sequential cart requests. case-05 infinite-money: deferred (loop-heavy, same timeout shape). case-06 encryption-oracle EXPERT: blocked (extension disables document.cookie, which the cookie-ciphertext attack requires). Non-green outcomes are harness limits, not skill defects.
- [x] 7. Iterate: no gap from labs. Payment-bypass backfill (2026-11-17, user request): added 3 publicly-readable sources (27 Jack Cable webhook/IPN spoofing, 28 Jsmon payment-gateway-bypass taxonomy, 29 Amjad Ali PayU gateway-callback replay) -> 24 sources/notes; made payment-gateway bypass first-class in SKILL.md (§2 four trust points, §4 levers), attack-surfaces.md (new section), manipulation-and-bypasses.md (levers), reporting.md. Confirmed via the user's logged-in H1 session that the 5 earlier-walled reports are "Access denied" even authenticated (limited disclosure, unreachable, not bypassed).
- [x] sources.md
- [x] Committed (2e32ee9 skill; payment-bypass backfill follow-up commit)

### Race Conditions
- [x] 1. Find: 20 candidates in `sources/race-conditions/_candidates.md` (2026-11-17), research-weighted (single-packet attack is the core technique): Kettle "Smashing the state machine" + single-packet-attack paper, PortSwigger topic, Flatt first-sequence-sync (expert), YesWeHack/Hackcraft/dev.to guides, Turbo Intruder docs; + 8 H1 reports (coupon/faucet/follow/invite/flag/etc) + practitioner writeups. Sub-variants: limit overrun, multi-endpoint, single-endpoint, partial-construction, rate-limit/OTP-brute bypass, double-spend, social-action, auth-flow token races.
- [x] 2. Filter: 20 kept (research spine reliably public; H1 reports may hit the sign-in/limited-disclosure wall as in business-logic).
- [x] 3. Scrape: 20 sources in `sources/race-conditions/` (2026-11-17; 19 full, 1 paywalled #19 xalgord preview-only, not bypassed). All 8 H1 reports came through full this run (coupon, Cosmos faucet $5k total, Slack survey, follow, undeletable member, invite-team, retest ~$2.1k, flag submission).
- [x] 4. Extract: 19 notes in `extracted/race-conditions/` (2026-11-17; 3 Sonnet batches + note 04 hand-written after a Sonnet safeguard blocked the first-sequence-sync research; tags normalized via _tags.md; em-dash + overlap checks clean). #19 dropped (redundant paywalled preview).
- [x] 5. Synthesize: SKILL.md + 5 references + sources.md (Opus, 2026-11-17). Spine = "a race is a check-then-act gap / short-lived sub-state; make requests collide in it via the single-packet attack; predict/probe/prove". References cover attack-surfaces, the single-packet attack (+ last-byte sync + first-sequence-sync), predict/probe/prove methodology, the sub-variant taxonomy with cases, reporting. All 19 notes cited.
- [x] 6. Test (2026-11-17): staged 5 eval cases. case-01 limit-overrun: PARTIAL race WON via 60-way parallel fetch burst (3 coupon stacks, $1337 -> $684.54, 51% off), proving the race + methodology, but green banner needs ~15 stacks in one sub-ms window = the single-packet attack, which this harness lacks (Kettle: lab is "near-impossible using multiple packets"). cases 02-05: not attempted (require Burp "send group in parallel" / Turbo Intruder). Eval phase tooling-blocked by design, NOT a skill defect.
- [x] 7. Iterate: none needed. Partial limit-overrun win validates the methodology; no skill gap surfaced. Full green-banner validation needs Burp + Turbo Intruder (documented in evals/README).
- [x] sources.md
- [ ] Committed

### Broken Access Control / Auth Bypass
- [x] 1. Find: 24 candidates in `sources/access-control/_candidates.md` (2026-11-17). Scope = authorization/access-control core (OWASP A01) + auth bypass; object-level IDOR cross-referenced to the idor skill, not duplicated. Sub-variants: vertical privesc (unprotected admin, security-by-obscurity, parameter/role-based, horizontal-to-vertical), MFLAC (API authz while UI hides), 403/401 + URL/method/header bypass (X-Original-URL, path %2e, method), multi-step, referer-based, auth bypass (JWT alg=none/nonE/key-confusion, OAuth redirect_uri->ATO, ROPC/MFA/email-verify bypass).
- [x] 2. Filter: 24 kept (research spine reliably public; H1 reports may hit the wall as in business-logic).
- [x] 3. Scrape: 24 sources in `sources/access-control/` (2026-11-17; mostly full, 08/10/20 partial, 19 paywalled-preview dropped). All H1 reports readable this run. #17 renamed to tenant-claim-bypass (real Auth0 bug is tenant/claim confusion, not none-alg).
- [x] 4. Extract (completed 2026-11-19, inline as Opus 4.8 per model rule: Agent enum exposes only `sonnet`=5.5, which cyber-flags; did not fall back to 5.5): 24 notes in `extracted/access-control/`. Resumed the 13 pending (04,05,06,07,15,16,17,18,20,21,22,23,24) + fixed truncated 12 and 14. `_tags.md` written (normalized). em-dash + Source/Tags checks clean. #19 (t4nv1 $8k OAuth ATO) folded in 2026-11-19 from the user's legit download in `Manual_downloads/` (prefix-match redirect_uri + same-domain open redirect via `/../` -> code leak -> ATO).
- [x] 5. Synthesize (2026-11-19, Opus 4.8): SKILL.md (83 lines) + 5 references (recognizing-and-surfaces, testing-methodology, 403-401-bypass, oauth-jwt-auth-bypass, reporting) + sources.md. Spine = "name the resource and action; what on the SERVER authorizes this caller for it? If the answer is the UI, a hidden route, a client-supplied id, or a forgeable claim, it's a bug". All 23 notes cited. em-dash clean.
- [x] 6. Test (2026-11-19, agent-run live, user-authorized PortSwigger exception): 5 eval cases, **5/5 PASS green banners** across distinct skill branches. case-01 unprotected-admin (force-browse robots.txt -> /administrator-panel), case-02 user-role-in-profile (roleid:2 mass-assignment in body; swapped from the cookie-based parameter lab because the harness can't overwrite an HttpOnly Admin cookie), case-03 URL-based bypass (X-Original-URL: /admin, validates Clario note 10), case-04 method-based bypass (POST 401 -> GET 200), case-05 multi-step (replay the confirmed=true final step as low-priv). Files in `evals/access-control/`.
- [x] 7. Iterate: no skill gap surfaced; every lab solved directly from the documented methodology. Harness notes recorded (fetch can't set Cookie/overwrite HttpOnly cookie -> cookie-value labs need Burp; some bypasses mutate state while returning non-2xx, confirm effect not status).
- [x] sources.md
- [x] Committed (ccb47d0, 2026-11-19: skill + 5 refs + sources.md + evals 5/5 + README.md + source/note 19; pushed to github AmanJ24/claude-bountycraft-skills)

### SQL Injection (in progress, started 2026-11-19)
- [x] 1. Find + 2. Filter: 24 candidates in `sources/sqli/_candidates.md`. Scope = classic SQLi end to end (in-band error/UNION, blind boolean/time, OOB/OAST, second-order, contexts incl. header/JSON/GraphQL/ORDER BY, auth bypass, WAF/filter bypass incl. JSON-operator, DBMS-specific escalation to file-read/RCE). NoSQLi cross-referenced, deferred to a future skill. 10 references (PortSwigger x4, HackTricks, YesWeHack, Claroty JSON-WAF, OWASP WAF-bypass, Invicti cheat/OOB) + 8 disclosed H1 findings + 6 technique writeups.
- [x] 3. Scrape (inline as Opus per model rule, no Sonnet 5.5 subagents): 16 sources scraped+written, full sub-variant coverage (finalized at 15, within 15-25 target): 01 PS topic, 02 PS UNION, 03 PS blind, 04 PS cheat-sheet (DBMS arsenal), 06 yeswehack methodology, 07 claroty JSON-WAF bypass, 12 h1-435066-graphql (Critical 10, SET SESSION context scanners miss), 13 h1-1046084-automattic UNION-in-path (MariaDB), 15 h1-1109311-acronis POST log param (sqlmap -r, auth bypass), 18 h1-2599826-dod User-Agent header boolean-blind (MySQL/SharePoint), 19 velstadt error->sqlmap->xp_cmdshell RCE (CVSS 10), 20 0x3adly SQLi->RCE four DBMS (xp_cmdshell/UDF/plpythonu/Java), 21 netspi second-order + OOB DNS (xp_dirtree), 22 vaadata WAF bypass via cookie (less-inspected input), 24 boumriga time-based + ghauri. FOLDED IN 2026-11-19: #23 iw-boolean-bootcamp (member-only, user-supplied via Manual_downloads/). Deferred as redundant (not scraped): 05 hacktricks, 08 owasp-waf, 09/10 invicti (DBMS/OOB refs covered by 04+06), 11 grab-formidable, 14 impresscms-boolean, 16 acronis-923020, 17 dod-2597543-blind (blind covered by 03/18/22/24). Can backfill if a gap surfaces.
- [x] 4. Extract (2026-11-19, inline as Opus): 16 notes in `extracted/sqli/` + `_tags.md` (normalized). em-dash + Source/Tags checks clean. 
- [x] 5. Synthesize (2026-11-19, Opus): SKILL.md (87 lines) + 5 references (detection-and-contexts, in-band-union-and-error, blind-oob-and-second-order, dbms-specific-and-escalation, waf-bypass-tooling-and-reporting) + sources.md. Spine = "find where your input lands in the query (context -> breakout) and how the app reveals the result (channel -> technique); then fingerprint the DBMS and escalate". All 15 notes cited. em-dash clean.
- [x] 6. Test (2026-11-19, agent-run live, user-authorized PortSwigger exception): 6 eval cases, **5/5 in-band PASS green** + 1 blind tooling-blocked. case-01 login bypass (`administrator'--`), case-02 UNION other-tables, case-03 UNION single-column concat, case-04 examine-DB `@@version` (MySQL 8.0.42), case-05 XML-encoding filter bypass (hex entities beat the keyword WAF, plain payload got 403 "Attack detected"). case-06 blind conditional-responses TOOLING-BLOCKED: injection point is the TrackingId cookie; extension blocks `document.cookie` (SecurityError) and fetch can't set Cookie header (same limit as business-logic encryption-oracle); all PS blind SQLi labs are cookie-based, OAST also needs Collaborator. Technique sourced (notes 03/18/22/24). Files in `evals/sqli/`.
- [x] 7. Iterate: no skill gap surfaced; every in-band channel solved directly from the methodology. Blind channel documented as harness-limited (drive via Burp).
- [x] sources.md
- [ ] Committed (completion commit pending; README stays as-is, already covers 6 skills)

### SSTI (DONE 2026-11-28; eval 2/2 EXPERT green)
- [x] 1. Find + 2. Filter: 24 candidates in `sources/ssti/_candidates.md`. Scope = SSTI end to end: detect/identify (polyglot, engine fingerprint tree), engine-specific exploitation (Jinja2/Mako/Tornado, Twig/Smarty/Blade, FreeMarker/Velocity/Groovy, ERB, Handlebars/EJS/lodash, Razor, Go), Jinja2 object traversal + sandbox escape, filter/WAF bypass (`?lower_abc`, `|attr`, request indirection), blind/OOB + error-based-blind (novel) + second-order/stored (email templates, double-render), escalation (RCE/file-read/SSRF). Spine = Kettle PortSwigger Research + BH US-15 + Academy + YesWeHack/Intigriti/Cobalt/OWASP-WSTG + "Successful Errors" blind whitepaper + PayloadsAllTheThings. Real: Synack FreeMarker, Gaurav $1200, Root-Me blind-filter, MeetCyber meta. H1: uber Jinja2 $10k, Shopify email-template $10k, Unikrn Smarty, Glovo signup-name, lodash, Acronis self-DoS (FP example). CSTI cross-referenced to `xss`, not duplicated; SpEL/OGNL noted adjacent.
- [x] 3. Scrape (2026-11-28, inline as Opus per model rule, no Sonnet 5.5 subagents): 15 sources in `sources/ssti/` (within 15-25 target, full sub-variant coverage). Spine 01 Kettle PortSwigger Research (= cand 02) + 03/04 Academy + 05 Intigriti + 07 Vaadata; engines 06 YesWeHack (no-quote RCE 8 engines) + 14 Synack FreeMarker (?lower_abc, stored email); sandbox 15 (PS custom-exploit lab user.setAvatar/gdprDelete) + 05 (_context enum); blind 10 Successful Errors (Error-Based + Boolean-Error-Based Blind, novel, SSTImap); real RCE 19 uber Jinja2 $10k / 20 Shopify Handlebars $10k / 21 Unikrn Smarty / 23 lodash CVE-2021-23337; stored 17 Gaurav Jinja2 $1200; false-positive 24 Acronis (CSTI-not-SSTI self-DoS). Scrape resolution + deferred list in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-28, inline as Opus): 15 notes in `extracted/ssti/` + `_tags.md` (normalized). em-dash + Source checks clean.
- [x] 5. Synthesize (2026-11-28, Opus): SKILL.md (72 lines) + 5 references (detection-and-identification, engine-payloads, sandbox-escape-and-object-chains, blind-and-filter-bypass, attack-surfaces-and-reporting) + sources.md. Spine = "is it evaluated server-side, which engine, what can I reach from inside it; Detect->Identify->Read/Explore/Attack". All 15 notes cited. CSTI gated as the key false positive (cross-ref xss). em-dash clean.
- [x] 6. Test (2026-11-28, agent-driven Chrome, user-authorized PortSwigger exception): ran the 2 EXPERT cases, **2/2 PASS green**. **case-06 sandboxed-FreeMarker** via the instantiation-free file-read chain after mapping the hardened sandbox (newInstance/invoke blacklisted, loadClass/getMethod open). **case-07 custom-exploit** via the note-15 developer-object chain (`user.setAvatar(path,'image/jpg')` -> `user.gdprDelete()`); correctly diagnosed as the object lab (dunders render empty, Python globals not in scope). Practitioner cases 01-05 deferred. Details + harness notes in `evals/ssti/README.md`.
- [x] 7. Iterate: backfilled the case-06 GAP (skill's FreeMarker gadgets leaned on `?new()`/`Execute`/`newInstance` from Kettle 2015, blocked by modern `DefaultMemberAccessPolicy`): added the instantiation-free `getProtectionDomain().getCodeSource().getLocation()...openStream().readAllBytes()` file-read chain + the "prefer direct-method-call getter chains over reflective instantiation when newInstance/invoke are blacklisted; map the sandbox first" rule to SKILL.md §4, engine-payloads.md (FreeMarker), and sandbox-escape-and-object-chains.md. case-07 surfaced no skill gap (note 15 already covers it). em-dash clean.
- [x] sources.md
- [x] Committed (WIP `ee545e1` after synthesize; completion commit after eval + backfill)

### NoSQL Injection (in progress, started 2026-11-28; autonomous run item 1/10)
- [x] 1. Find + 2. Filter: 16 candidates in `sources/nosqli/_candidates.md`. Scope = NoSQLi end to end: detect (syntax-injection fuzz, operator injection JSON-body vs bracket notation, boolean differential), operator injection (`$ne`/`$gt`/`$regex`/`$in`/`$exists`/`$or` auth bypass + record selection), syntax injection / server-side JS (`$where`/`mapReduce`/`$function` boolean+time oracle, error-based exfil, RCE/DoS), blind extraction (`$regex` char-by-char, `$where`+`Object.keys` field enum, time-based), contexts (JSON body, bracket/dot params, GraphQL, Mongoose ORM `populate.match`, PHP operator-replacement), engines (MongoDB primary + Redis/CouchDB/Cassandra), prevention. Spine = PortSwigger Academy + 3 labs (detect/bypass-auth/extract-unknown-fields) + Intigriti + HackTricks + PayloadsAllTheThings + Invicti cheat sheet + SentinelOne. Real: Rocket.Chat H1 #1130874 ($where RCE) + CVE-2021-22911 ($regex token takeover) + Mongoose CVE-2024-53900/CVE-2025-23061. SQLi is the sibling (cross-ref sqli skill). 4 PortSwigger NoSQLi labs are all JSON/param-based -> driveable via fetch (good eval targets, no OOB/cookie blockers expected).
- [x] 3. Scrape (2026-11-28, inline as Opus): 12 source files in `sources/nosqli/` covering ~15 distinct sources (PS labs 02/03/04 folded into 01). Engines: MongoDB (deep) + CouchDB/Redis/Cassandra/Elasticsearch/Memcached/Neo4j-Cypher/Mongoose-ODM/GraphQL. Techniques: operator injection (auth bypass), syntax/$where JS exec, blind (boolean/time/$regex/Object.keys), novel error-based (SensePost), second-order, PHP operator-replacement, bracket-notation, duplicate-key. Real: Rocket.Chat CVE-2021-22910 RCE chain (14), Mongoose CVE-2024-53900/CVE-2025-23061, CouchDB CVE-2017-12635/12636, Aquila CMS CVE-2024-48573, Cockpit $func RCE. Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-28, inline as Opus): 12 notes in `extracted/nosqli/` + `_tags.md` (normalized; CVE index). em-dash clean.
- [x] 5. Synthesize (2026-11-28, Opus): SKILL.md (69 lines) + 5 references (detection-and-contexts, operator-injection, server-side-js-and-syntax, blind-and-extraction, engines-orm-and-reporting) + sources.md. Spine = "operator injection (object where a string was expected) vs syntax injection (break the query / run $where JS); detect -> classify -> exploit; read back via reflected/boolean/timing/error channel". All 12 notes cited. CVEs woven in. em-dash clean.
- [x] 6. Test (2026-11-28, agent-driven via same-origin fetch, rode the user's live PortSwigger session): **4/4 PortSwigger NoSQLi labs GREEN**. case-01 detect (syntax override `'||1||'` shows unreleased), case-02 operator auth bypass (`{"$regex":"admin.*"}`), case-03 extract-data (`$where` boolean oracle, 8-char password char-by-char), case-04 extract-unknown-fields (`$where` + `Object.keys` found `resetPwdToken`, extracted 16-char token, reset carlos's password, logged in). Details in `evals/nosqli/README.md`.
- [x] 7. Iterate: no skill gap surfaced; all 4 labs solved directly from the methodology. Harness notes recorded (fetch-driven, in-page secret handling, 45s chunking, single-use reset token).
- [x] sources.md
- [x] Committed (completion commit below; auto-pushed)

### NoSQLi = DONE (2026-11-28; eval 4/4 green). Autonomous run advances to XXE (queue item 2).

### XXE (in progress, started 2026-11-29; autonomous run item 2/10)
- [x] 1. Find + 2. Filter: 19 candidates in `sources/xxe/_candidates.md`. Scope = XXE end to end: classic in-band file read, SSRF (incl. cloud metadata/IMDS), blind OOB exfil (external DTD + parameter entities), error-based (remote + local-DTD reuse), DoS (Billion Laughs / Quadratic / Parameter Laughs), hidden surface (XInclude, file upload SVG/DOCX/XLSX/PPTX, content-type pivot JSON->XML, SAML/SOAP/RSS), protocols (file/http/ftp/gopher/jar/netdoc/data/php-wrappers/expect), WAF bypass (UTF-16/UTF-7, HTML-entity, CDATA-wrap, parameter-entity indirection), escalation to RCE (PHP expect/phar, Java XMLDecoder/Axis-deploy, XSLT Saxon), second-order, prevention per-parser (Java/.NET/PHP/Python/libxml2). Spine = PortSwigger Academy (topic + blind) + web-in-security RUB DTD taxonomy + PayloadsAllTheThings + YesWeHack + Intigriti + HackTricks + OWASP prevention + chs.us CVE corpus.
- [x] 3. Scrape (2026-11-29, inline as Opus per model rule, no Sonnet 5.5 subagents): 14 source files in `sources/xxe/` covering 15-20+ distinct sources. 01 PS topic, 02 PS blind (OOB/error/local-DTD), 03 YesWeHack (parsers-hide, file-upload, content-type, SSRF-IMDS, RCE wrappers, bypasses), 04 Intigriti (external-DTD filter bypass, UTF-7, expect/phar/filter, second-order), 05 PATT (full payload arsenal, exotic files DOCX/XLSX/SVG/SOAP, DoS, tools), 06 HackTricks (jar: upload-hold trick, RSS, system-DTD), 07 OWASP prevention (per-parser defaults: Java/.NET4.5.2/PHP/Python/libxml2.9), 08 Invicti OOB, 11 web-in-security (RUB academic taxonomy: DoS/classic/evolved/OOB/SSRF/schema/XInclude/XSLT + CDATA-wrap + attribute-value + netdoc), 12 chs.us (~20 CVE corpus + Honoki/Bugcrowd chains + GeoNetwork Saxon-XSLT RCE + SYSTEM URI schemes), 13 OPSWAT SVG (CVE-2020-10799 svglib/lxml resolve_entities). Real H1: 15 drchrono (C-CDA import->file read), 17 DoD PeopleSoft (CVE-2017-3548, XXE->SSRF localhost->Axis deploy->RCE), 19 Ping Identity (SAML metadata import->SSRF oracle). Deferred (coverage saturated): 09 h3xStream (JS-only render), 10/14/16/18 (ASP.NET/ftp-exfil surfaces already covered). Scrape resolution + CVE corpus in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29, inline as Opus): 14 notes in `extracted/xxe/` + `_tags.md` (sub-variant/protocol/bypass/parser/CVE indexes). em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): SKILL.md + 5 references (detection-and-attack-surface, file-read-ssrf-and-protocols, blind-oob-and-error-based, bypasses-encoding-and-dos, escalation-cves-and-reporting) + sources.md. Spine = "you control part of an XML doc parsed with external-entity/DTD resolution on; 3 questions - can I add a DOCTYPE (else XInclude), is it reflected (else blind OOB/error), is egress blocked (else local-DTD error-based); detect->channel->read/SSRF->escalate". All 14 notes cited. SSRF downstream cross-ref to ssrf skill. em-dash clean.
- [ ] 6. Test (PS XXE labs: file-read + SSRF + XInclude + file-upload + content-type are in-band fetch-driveable; blind OOB/parameter-entity + error-based-via-external-DTD need a public attacker-DTD host + Collaborator -> likely tooling-blocked like prior OOB labs, document honestly; local-DTD-reuse is error-reflected so may be driveable)
- [ ] 7. Iterate
- [x] sources.md
- [ ] Committed (WIP after scrape done; synthesize WIP below; completion after eval)

### Backlog (autonomous queue; see AUTONOMOUS RUN PLAN at top)
- [ ] OS Command Injection, Insecure Deserialization, File Upload, Path Traversal, CSRF, CORS, Web Cache Poisoning, Prototype Pollution
- Note (2026-11-17): user added Burp MCP -> single-packet attack (race), Collaborator/OOB (blind SSRF), Intruder (blind SQLi) now possible for evals. Offer to retro-validate race limit-overrun green banner.

## Future (not in pilot, do not build without explicit ask)
- Phase 2: assistive active testing (human fires requests)
- Phase 3: semi-autonomous, scope-file gated
