# Progress

## MORNING SUMMARY - Queue 2 Tier 1 run (2026-12-24, overnight, you were away)

Built all 5 Queue 2 Tier 1 skills in the order you gave (JWT -> GraphQL -> OAuth -> Web LLM -> HTTP
Request Smuggling), each fully before the next. Every skill: ~7-10 real sources scraped (Firecrawl, no
paywall bypass, paraphrased), extracted notes + `_tags.md`, SKILL.md + 5 references + sources.md,
em-dash clean, committed and pushed to origin main after each step.

DONE (all 5):
- **JWT** - COMPLETE. Eval **7/8 PortSwigger labs GREEN** incl. the EXPERT algorithm-confusion. Big find:
  JWT labs are fully driveable via curl+Python crypto despite the HttpOnly-session-cookie wall. 8th lab
  (algorithm-confusion no-exposed-key) is sig2n compute-limited (pure-Python `s^65537` too slow, no
  gmpy2/Docker), not a skill defect.
- **GraphQL** - COMPLETE. Eval **4/5 GREEN** (private-posts, field-exposure, hidden-endpoint, brute-force)
  + CSRF vuln & PoC proven. Fully curl-driveable.
- **OAuth 2.0 / OIDC** - COMPLETE. Eval **1/5 GREEN** (implicit-flow auth bypass, logged in as carlos)
  + the open-redirect token-theft chain PROVEN end-to-end (token exfiltrated to the exploit server).
- **Web LLM attacks** - COMPLETE. Eval **2/4 GREEN** (excessive agency via debug_sql; OS command
  injection via the LLM newsletter API, backticks).
- **HTTP Request Smuggling** - RESEARCH-COMPLETE. Eval PENDING-BURP.

PENDING / NEEDS BURP OR A LOGIN (for you to finish on return):
- **Needs Burp**: HTTP Request Smuggling eval (all labs need raw malformed HTTP/1 over a single reused
  connection; `burp` MCP was DOWN/ECONNREFUSED and Burp not running). Also the standing Burp-gated
  retro-evals (Insecure Deser, blind SQLi, Race single-packet, SSRF/XXE/OS-cmd OOB).
- **Victim-bot was NOT dispatching this session** (0 victim hits across many exploit-server deliveries):
  blocked the 4 OAuth exploit-server labs (redirect_uri hijack, forced linking, proxy page, open-redirect
  green banner) and the GraphQL CSRF green banner. The vulns/PoCs are proven; only the simulated-victim
  delivery failed. Prior CSRF/CORS labs solved via deliver on 2026-11-29, so this is an environment issue.
  Re-run these when the victim bot is back.
- **CAPTCHA (safety rule)**: the 2 Web LLM cross-user labs (indirect prompt injection, insecure output
  handling EXPERT) require posting a product review gated by an image CAPTCHA; I must not solve CAPTCHAs,
  so these were not driven (payloads documented).
- **No login was needed**: your PortSwigger Chrome session was live all run; I never entered a password.

Nothing is blocked on me. GitHub: AmanJ24/claude-bountycraft-skills, all pushed. 23 skills total now.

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

**Eval-pending list (skills shipped research-complete, user to run/finish evals on return):**
- Insecure Deserialization (item 4/10): all 10 PortSwigger labs are session-COOKIE-based; the Claude-in-Chrome extension disables document.cookie (read+write) and fetch can't set Cookie, so the serialized blob can't be tampered/injected in-agent; gadget-chain labs also need ysoserial/phpggc/phar. Drive via Burp (edit the session cookie) + ysoserial/phpggc. Methodology validated against sources; NOT a skill defect.

## QUEUE 2 - expansion (planned 2026-12-23, after the 10-item pilot queue completed)

Pilot queue done (18 skills shipped). Queue 2 extends coverage to high-bounty web classes that are
distinct from the existing skills, have real disclosed writeups, AND have PortSwigger labs (so evals are
possible). Same per-skill pipeline as the shipped skills (Find -> Filter -> Scrape ~15-20 -> Extract ->
SKILL.md + 5 refs + sources.md -> Eval -> Iterate -> commit + push). Paraphrase never copy; em-dash clean;
quality bar = expert-lab + real-world (`memory/skill-quality-bar.md`); eval only the hard/EXPERT labs
(`memory/eval-focus-hard-labs.md`).

**Burp dependency:** building a skill (research + synthesis) needs NO Burp and NO live labs; only the eval
step does. The Burp MCP server (added 2026-11-17) unblocks the eval walls documented below - Request
Smuggling (single-packet/Turbo Intruder), OOB/Collaborator labs, blind SQLi/cookie labs, Race single-packet.
Start Burp Suite with the MCP extension before any Burp-gated eval or retro-validation.

### Tier 1 (highest value - do first)
- [x] 1. **HTTP Request Smuggling** - DONE research-complete 2026-12-24 (Queue 2 build order skill 5/5, LAST;
  eval PENDING-BURP, Burp not running). See "### HTTP Request Smuggling (Queue 2)" status block below.
- [x] 2. **JWT attacks** - DONE 2026-12-24 (Queue 2 build order skill 1/5; eval 7/8 GREEN, 8th in progress).
  See "### JWT attacks (Queue 2)" status block below.
- [x] 3. **GraphQL API vulnerabilities** - DONE 2026-12-24 (Queue 2 build order skill 2/5; eval 4/5 GREEN +
  CSRF vuln/PoC proven). See "### GraphQL (Queue 2)" status block below.
- [x] 4. **OAuth 2.0 / OIDC** - DONE 2026-12-24 (Queue 2 build order skill 3/5; eval 1/5 GREEN + EXPERT-grade
  token-theft chain proven end-to-end; rest victim-bot-gated). See "### OAuth (Queue 2)" status block below.
- [x] 5. **Web LLM attacks** - DONE 2026-12-24 (Queue 2 build order skill 4/5; eval 2/4 GREEN, 2 CAPTCHA-gated).
  See "### Web LLM (Queue 2)" status block below.

## QUEUE 2 BUILD STATUS (started 2026-12-24, order: JWT -> GraphQL -> OAuth -> Web LLM -> Request Smuggling)

Build order per the user's /goal (differs from the Tier-1 listing order: Request Smuggling is LAST because
its eval is Burp-gated and Burp is not running). Same pipeline as the 18 shipped skills. Scrape via
Firecrawl MCP (no paywall bypass). Opus inline only, no subagents. Auto-push each commit.

### JWT attacks (Queue 2) = DONE 2026-12-24 (eval 7/8 GREEN incl. 1 of 2 EXPERT; 8th EXPERT compute-limited)
- [x] Find+Filter: 10 sources in `sources/jwt/_candidates.md` (PS topic+alg-confusion, Auth0/McLean foundational, TrustedSec, AppSec Labs, Vaadata, Jsmon, HackTricks, BreachLine, + REAL Alvin alg=none directory-enum). 15-20+ distinct techniques/CVEs.
- [x] Scrape: 10 source files in `sources/jwt/`. em-dash clean (authored files).
- [x] Extract: 10 notes + `_tags.md` in `extracted/jwt/`.
- [x] Synthesize: `skills/jwt/SKILL.md` + 5 refs (recognizing-and-surfaces, signature-bypass-and-weak-secrets, header-injection-jwk-jku-kid, algorithm-confusion-and-crypto, claims-replay-and-reporting) + sources.md. Spine = "a JWT is a signed self-contained claim; every attack is forge-a-token-the-server-accepts (defeat the signature check) OR abuse the claims of one it already trusts". em-dash clean.
- [x] Eval (agent-driven curl + Python `cryptography`/`hmac` + `hashcat -m 16500`, rode the user's live PortSwigger session to launch): **7/8 PortSwigger JWT labs GREEN** incl. the EXPERT algorithm-confusion. unverified-sig, alg=none, weak-key (cracked `secret1`), jwk injection, jku injection (exploit-server-hosted JWKS), kid path traversal (`/dev/null` empty key), algorithm-confusion (jwks->X.509 PEM->HS256 confusion). 8th lab (algorithm-confusion-no-exposed-key EXPERT): needs sig2n key-derivation from 2 tokens; pure-Python `s^65537` on 2048-bit int is ~71s/token and no gmpy2/sympy/Docker in harness -> compute-limited, NOT a skill defect (confusion technique proven by the exposed-key EXPERT). **KEY WIN: JWT labs are fully driveable despite the HttpOnly-session-cookie wall - curl sets Cookie freely and the attack is HTTP + offline crypto, so the document.cookie wall that blocked insecure-deser/blind-SQLi does NOT apply.** Details in `evals/jwt/README.md`.
- [x] Iterate: no skill gap surfaced; every technique mapped 1:1 onto a solved lab.
- [x] Committed WIP scrape + WIP synth; completion commit = this run; auto-pushed.

### GraphQL (Queue 2) = DONE 2026-12-24 (eval 4/5 GREEN; CSRF vuln+PoC proven, victim-bot delivery not registering this session)
- [x] Find+Filter: 9 sources in `sources/graphql/_candidates.md` (PS topic+all-labs-walkthrough, YesWeHack, HackTricks, OWASP cheat sheet, chs.us, Vaadata, WunderGraph 13-vulns, + REAL Detectify/Bottarini New Relic parameter-smuggling). 2 Medium real writeups were member-only (paywalled) -> listed/skipped.
- [x] Scrape: 9 source files. em-dash clean (authored).
- [x] Extract: 9 notes + `_tags.md`.
- [x] Synthesize: `skills/graphql/SKILL.md` + 5 refs (recognizing-and-discovery, schema-discovery-and-introspection, access-control-idor-and-mass-assignment, batching-dos-csrf-and-injection, methodology-tooling-and-reporting) + sources.md. Spine = "one endpoint, ask for exactly the fields/objects you name; abuse per-field authorization or the request shape (batching/DoS/CSRF)". em-dash clean.
- [x] Eval (curl + Python, rode the user's live PortSwigger session): **4/5 GREEN** - private-posts (introspect postPassword -> getBlogPost(id:3)), accidental-field-exposure (getUser(id:1) admin creds -> GraphQL-login as admin -> delete carlos), hidden-endpoint (/api GET-only + `__schema`-newline introspection bypass + deleteOrganizationUser), brute-force-bypass (one request, ~95 login aliases -> carlos:ranger). CSRF lab: vuln CONFIRMED (urlencoded changeEmail accepted, no token) + correct auto-submit PoC hosted, but DELIVER_TO_VICTIM registered ZERO victim (10.0.0.x) visits in the exploit-server log across 4 deliveries -> victim-bot not dispatched this session (same class as XXE/OS-cmd-inj OOB victim-delivery; prior CSRF/CORS labs DID solve via deliver on 2026-11-29). NOT a skill defect. Details in `evals/graphql/README.md`.
- [x] Iterate: no skill gap surfaced; every technique mapped 1:1 onto a lab. DRIVEABILITY note: GraphQL fully curl-driveable (POST JSON/urlencoded to one endpoint); GraphQL login sets a Path=/graphql session cookie so resend it to all paths for /my-account and /admin.
- [x] Committed WIP scrape + WIP synth; completion commit = this run; auto-pushed.

### OAuth 2.0 / OIDC (Queue 2) = DONE 2026-12-24 (eval 1/5 GREEN + token-theft chain proven; 4 labs victim-bot-gated this session)
- [x] Find+Filter: 8 sources in `sources/oauth/_candidates.md` (PS topic + Hidden-OAuth-attack-vectors research, HackTricks oauth-to-ATO, PayloadPlayground, DecryptionDigest, + REAL Salt Oh-Auth mass ATO, TruffleSecurity mishandled-tokens, Youssef open-redirect token-theft). No hard paywalls this run.
- [x] Scrape: 8 source files. em-dash clean (authored).
- [x] Extract: 8 notes + `_tags.md`.
- [x] Synthesize: `skills/oauth/SKILL.md` + 5 refs (recognizing-and-recon, redirect-uri-and-token-theft, state-csrf-and-account-linking, token-validation-scope-and-oidc, methodology-and-reporting) + sources.md. Spine = "the client trusts a code/token/identity that crosses the browser; steal it (redirect_uri/open-redirect), forge/replay the flow (no state), or exploit unverified trust (token audience/email/scope) -> ATO". Covers redirect_uri bypass ladder, implicit leakage, forced linking, token substitution (Salt), exposed-token pivot (Truffle), scope upgrade, PKCE downgrade, token binding, mix-up, and OIDC server-side SSRF (dynamic registration/request_uri/webfinger, Hidden OAuth). em-dash clean.
- [x] Eval (browser + curl, rode the user's live PortSwigger session): **1/5 GREEN + EXPERT-grade chain PROVEN end-to-end**. Implicit-flow auth bypass GREEN (logged in as carlos: client `/authenticate` trusts posted email; captured a real wiener token via a same-origin iframe reading the callback fragment, POSTed with email=carlos). Stealing-tokens-via-open-redirect: full chain PROVEN end-to-end (redirect_uri `/oauth-callback/../post/next?path=EXPLOIT` + on-site open redirect + implicit fragment -> access_token exfiltrated to the exploit-server access log); green banner blocked only by the dead victim bot. redirect_uri-hijack / forced-linking / proxy-page: victim-bot-gated, not driven. **VICTIM BOT NOT DISPATCHING this session** (0 victim 10.0.0.x hits across GraphQL CSRF + this OAuth lab over many deliveries) - same wall as XXE/OS-cmd-inj OOB; prior CSRF/CORS labs solved via deliver on 2026-11-29, so it is an environment issue, NOT a skill defect. Details in `evals/oauth/README.md`.
- [x] Iterate: no skill gap surfaced; every technique mapped onto a lab. Harness note: OAuth login labs use an oauth-server interaction (sign-in + consent) + implicit fragment; the trust-the-POST bypass is fully driveable, the exploit-server labs need the victim bot.
- [x] Committed WIP scrape + WIP synth; completion commit = this run; auto-pushed.

### Web LLM attacks (Queue 2) = DONE 2026-12-24 (eval 2/4 GREEN; 2 cross-user labs CAPTCHA-gated by safety rule)
- [x] Find+Filter: 7 sources in `sources/web-llm/_candidates.md` (PS topic, OWASP LLM01 + Promptfoo OWASP Top 10, HackTricks AI-prompts, + REAL Bugcrowd [AWS-metadata/PDF cases], Usama all-labs walkthrough, Rehberger/Embrace-The-Red foundational). No paywalls.
- [x] Scrape: 7 source files. em-dash clean (authored).
- [x] Extract: 7 notes + `_tags.md`.
- [x] Synthesize: `skills/web-llm/SKILL.md` + 5 refs (recognizing-and-methodology, prompt-injection-direct-and-jailbreak, indirect-injection-and-cross-user, excessive-agency-and-output-handling, methodology-tooling-and-reporting) + sources.md. Spine = "the LLM is an SSRF-like server-side component with agency; inject instructions (direct/indirect) to make it reach data, a dangerous API (chaining to SQLi/OS-cmd/path-traversal/SSRF-cloud-metadata), another user, or an output sink (XSS/markdown-exfil)". Maps OWASP LLM Top 10. em-dash clean.
- [x] Eval (live-chat WebSocket `wss://LAB/chat` driven from page JS + curl): **2/4 GREEN**. Excessive agency (enumerated APIs, abused `debug_sql` -> `DELETE FROM users WHERE username='carlos'`). Vuln-in-LLM-APIs (OS command injection via newsletter-subscribe email; `$()` rejected as invalid email but `` `rm /home/carlos/morale.txt`@... `` backtick form accepted and executed). Indirect-prompt-injection + insecure-output-handling (EXPERT): BOTH require posting a product review that the carlos-bot's chat ingests, and the review form is protected by an IMAGE CAPTCHA (`invalid-captcha=true` without it). Completing/bypassing CAPTCHAs is prohibited by the safety rules, so these 2 were not driven to green - a SAFETY-POLICY limitation, NOT a skill defect (the injection technique + exact `delete_account()` payload are documented; enumeration confirmed the lab LLM has a no-param delete_account that deletes the current user = what makes the carlos-triggered injection work). Details in `evals/web-llm/README.md`.
- [x] Iterate: no skill gap surfaced; techniques matched refs. Harness note: Web LLM labs use a WS chat (send `READY` then `{"message":...}`, read `{user,content}`); in-band labs fully driveable, cross-user labs CAPTCHA+bot-gated.
- [x] Committed WIP scrape + WIP synth; completion commit = this run; auto-pushed.

### HTTP Request Smuggling (Queue 2) = DONE research-complete 2026-12-24 (eval PENDING-BURP; Burp not running)
- [x] Find+Filter: 7 sources in `sources/http-request-smuggling/_candidates.md` (PS topic + exploiting + CL.0, Kettle 2019 "Request Smuggling Reborn" + 2022 "Browser-Powered Desync", HackTricks, + REAL jayeshkunwal basics-to-bounty). No paywalls.
- [x] Scrape: 7 source files. em-dash clean (authored).
- [x] Extract: 7 notes + `_tags.md`.
- [x] Synthesize: `skills/http-request-smuggling/SKILL.md` + 5 refs (recognizing-and-architecture, classic-cl-te-te-cl-te-te, cl0-http2-and-client-side-desync, detection-and-confirmation, impacts-and-reporting) + sources.md. Spine = "two chained servers disagree about where a request ends (CL vs TE, or a server ignores the body); your leftover bytes prepend to the next user's request -> control bypass / session capture / cache poison / no-interaction XSS". Covers CL.TE/TE.CL/TE.TE, CL.0/H2.0, HTTP/2-downgrade + CRLF injection, connection-state, client-side desync, pause-based; timing-first detection + single-connection confirmation + pipelining disambiguation. em-dash clean.
- [x] Eval: **PENDING-BURP, NOT DRIVEN**. All PortSwigger request-smuggling labs need raw malformed HTTP/1 (conflicting/obfuscated CL/TE, exact byte counts, no auto-Content-Length) over a single reused connection, or HTTP/2-downgrade / single-packet primitives. Browser fetch/XHR and curl cannot craft/control these; Burp (Repeater single-connection / HTTP Request Smuggler / Turbo Intruder) is required. `burp` MCP DOWN this session (ECONNREFUSED) and Burp not running -> eval deferred. Documented tooling wall (pilot already flagged this as Burp-gated), NOT a skill defect; the methodology maps 1:1 onto the lab ladder in `evals/http-request-smuggling/README.md`. Retro-validate in a Burp session alongside the other Burp-gated evals.
- [x] Committed WIP scrape + WIP synth; completion commit = this run; auto-pushed.

### Tier 2 (strong follow-ups)

### QUEUE 2 TIER 2 build (started 2026-12-24, after Tier 1): order Web Cache Deception -> WebSockets -> Host header -> DOM-based. README updated to 23 skills first (user request). Retro-validation stays PENDING.

- [x] 6. **Web Cache Deception** - DONE 2026-12-24 (Tier 2 skill 1/4). 6 sources (PS topic + Omer Gil foundational + PayloadPlayground + Doyhenard "Gotta cache em all" + PayloadsAllTheThings + REAL lab walkthrough), 6 notes + _tags, SKILL.md + 5 refs (recognizing-and-surfaces, discrepancies-and-delimiters, detection-and-cdn-specifics, arbitrary-wcd-and-poisoning, reporting-and-prevention) + sources.md. Spine = "cache keys a URL as a static asset but the origin routes it to an authenticated page; the seam is path-mapping/delimiter/delimiter-decoding/normalization". Eval: **mechanism PROVEN end-to-end on my own account** via curl (`/my-account;wcdtest.js` -> origin strips `;`, returns my account page, x-cache miss->hit, max-age=30 = authenticated page cached under a .js URL); green banner needs exploit-server deliver-to-victim to cache CARLOS's page and the **victim bot was down this session** (0 victim hits; same wall as OAuth/GraphQL this run), NOT a skill defect. em-dash clean. Details in `evals/web-cache-deception/README.md`. Committed + pushed.
- [ ] 7. **WebSockets** - cross-site WebSocket hijacking (CSWSH), message tampering -> XSS/SQLi, missing
  origin check. PortSwigger labs (exploit-server driven, driveable).
- [ ] 8. **Host header attacks** - password-reset poisoning, web-cache/routing abuse, auth bypass, SSRF via
  Host/X-Forwarded-Host, connection-state attacks. Overlaps WCP/SSRF but distinct; PortSwigger labs.
- [ ] 9. **DOM-based (beyond XSS)** - DOM clobbering, DOM-based open redirect, cookie-manipulation, link
  manipulation, web-message bugs. PortSwigger "DOM-based vulnerabilities" labs. Cross-ref xss/prototype-
  pollution (shares the source->sink DOM model).

### Tier 3 (round out coverage)
- [ ] 10. **Clickjacking** - frame-busting bypass, UI redress + prefilled-form, multistep. PortSwigger labs.
- [ ] 11. **Information disclosure** - verbose errors, source/backup/temp files, debug endpoints, version
  leakage, git/`.DS_Store`/swagger exposure. PortSwigger labs; lower severity, high frequency.
- [ ] 12. **API security / mass assignment (consolidation)** - OWASP API Top 10 angle: BOLA/BFLA (cross-ref
  idor/access-control), mass assignment / autobinding, excessive data exposure, improper inventory. Could be
  a consolidation skill tying the API-layer threads together rather than a brand-new class.

**Suggested first build:** JWT or GraphQL (fully in-band -> self-eval without Burp). Request Smuggling is
the highest-value but its eval is Burp-gated, so pair it with a Burp session. Retro-validation of the
pilot's Burp-gated/harness-walled evals (Insecure Deser 0/10, blind SQLi, Race single-packet, SSRF/XXE/
OS-cmd-inj OOB, WCP cache-key-injection/normalization/fat-GET) runs in the same Burp sessions.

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
- [x] 6. Test (2026-11-29, agent-driven via same-origin fetch + exploit server, rode the user's live PortSwigger session): **6/9 PortSwigger XXE labs GREEN**, every in-band-observable lab first try incl. the EXPERT. case-01 file-read (`file:///etc/passwd` in productId), case-02 SSRF (IMDS role `admin` -> IAM creds), case-06 error-based via remote external DTD (hosted on exploit server, in-band FileNotFoundException), case-07 EXPERT local-DTD reuse (docbookx.dtd `%ISOamso` redefinition -> /etc/passwd in error), case-08 XInclude (`parse="text"` into server-side XML doc), case-09 SVG upload (Batik rasterized hostname `f064a37f7805`, submitted via /submitSolution `{"correct":true}`). NOT solved: case-03/04/05 pure OOB-interaction labs - case-05 attempted fully (exfil DTD stored, both `?x=` and path form, triggered; lab is blind + exploit-server access log recorded ZERO lab-backend requests here), case-03/04 detection-only. Documented OOB-eval limitation, NOT a skill gap (same external-DTD chain solved case-06, local-DTD solved case-07, SSRF outbound worked case-02). Details in `evals/xxe/README.md`.
- [x] 7. Iterate: no skill gap surfaced; all 6 solved first try directly from the methodology (channel-selection logic reflected->in-band / blind+egress->OOB / egress-blocked->local-DTD-error matched every lab). Harness notes recorded (fetch + exploit-server driving, in-page secret handling, Submit-solution modal froze renderer -> recovered via /submitSolution POST, OOB needs Collaborator).
- [x] sources.md
- [x] Committed (WIP scrape + WIP synthesize done; completion commit below, auto-pushed)

### XXE = DONE (2026-11-29; eval 6/9 green incl. EXPERT; 3 OOB labs Collaborator-limited). Autonomous run advances to OS Command Injection (queue item 3).

### OS Command Injection (in progress, started 2026-11-29; autonomous run item 3/10)
- [x] 1. Find + 2. Filter: 20 candidates in `sources/os-command-injection/_candidates.md`. Scope = OS command injection end to end: direct/in-band (separators `;|&&&||` newline, inline `$()`/backticks), blind (time-based ping/sleep, output-redirect to webroot, OOB DNS/HTTP exfil), second-order/stored, ARGUMENT/flag injection (CWE-88, distinct: inject flags into gm/convert/tar/curl/ssh/git/find/wget/zip/mvn), filter/WAF bypass (IFS, brace expansion, wildcards, quotes, hex, case), contexts (image processing ImageMagick/Ghostscript/ffmpeg, PDF/ExifTool, ping/dig tools, archive utils, CGI routers, network-device CLIs), Windows cmd.exe/PowerShell specifics, library sinks (Ruby Kernel#open pipe, Node exec vs execFile, PHP proc_open string), prevention (avoid shell, list-form execve, `--` sentinel, escapeshellarg not escapeshellcmd). Spine = PortSwigger + YesWeHack + PATT + HackTricks + Vaadata + OWASP defense + Vulnsy; real = Imgur gm-convert, Basecamp ImageMagick/Ghostscript, Synack eMerge blind-RCE-DNS, Ruby Net::FTP. AVOIDED the disputed/AI-slop curl H1 reports.
- [x] 3. Scrape (2026-11-29, inline as Opus per model rule, no Sonnet 5.5 subagents): 11 source files in `sources/os-command-injection/` covering 15-20+ distinct (Vulnsy 07 folds ~48 payloads + argument-injection gadget table + 2024 CVE table; HackTricks 04 folds ~15 modern real cases incl. ExifTool/JVM/second-order; PATT 03 + OWASP 06 comprehensive). 4 disclosed real-world: 15 Imgur gm-convert argument-injection RCE (Critical, CVE-2016-10033 context), 16 Basecamp ImageMagick/Ghostscript upload RCE (CVE-2017-8291, $5k), 18 Ruby Net::FTP Kernel#open pipe RCE (CVE-2017-17405), 19 Synack eMerge E3 blind-RCE-over-DNS methodology (CVE-2019-7256). Scrape resolution + CVE corpus in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29, inline as Opus): 11 notes in `extracted/os-command-injection/` + `_tags.md` (sub-variant/separator/argument-gadget/bypass/Windows/CVE indexes). em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): SKILL.md + 5 references (detection-and-contexts, blind-techniques, argument-injection, filter-waf-bypass-and-windows, prevention-tooling-and-reporting) + sources.md. Spine = "input reaches a shell OR an argv array; two shapes - command injection (metacharacter breaks out -> new command) vs argument injection (a `-`-value becomes a flag that bends a known binary, no shell needed); detect -> classify -> pick a channel (reflected/time/webroot-redirect/OOB) -> escalate". All 11 notes cited. Code-eval/SSTI cross-ref to ssti skill. em-dash clean.
- [x] 6. Test (2026-11-29, agent-driven via same-origin fetch, rode the user's live PortSwigger session): **3/5 PortSwigger OS-command-injection labs GREEN**, all first try, incl. both blind techniques. case-01 simple in-band (`storeId=1 & whoami &` -> `peter-j7itSo`), case-02 blind time-delay (PROPORTIONAL oracle proven: ping -c 1 = 259ms vs ping -c 10 = 9473ms in the feedback email field), case-03 blind output-redirection (`||whoami>/var/www/images/out.txt||` then GET /image?filename=out.txt -> `peter-X7W3Ch`). NOT solved: case-04/05 pure OOB-interaction labs (DNS lookup to Burp Collaborator; no in-band channel unlike the XXE error-based lab). Documented OOB-eval limitation, NOT a skill gap (injection + exploitation fully proven by case-01/02/03, same sink). Details in `evals/os-command-injection/README.md`.
- [x] 7. Iterate: no skill gap surfaced; all 3 solved first try directly from the methodology (channel-selection reflected->in-band / blind+writable-webroot->redirect / blind+async->OOB matched every lab). Harness notes recorded (fetch-driven, fresh csrf per feedback submit, performance.now() timing differential, OOB needs Collaborator).
- [x] sources.md
- [x] Committed (WIP scrape + WIP synthesize done; completion commit below, auto-pushed)

### OS Command Injection = DONE (2026-11-29; eval 3/5 green incl. both blind techniques; 2 OOB labs Collaborator-limited). Autonomous run advances to Insecure Deserialization (queue item 4).

### Insecure Deserialization (in progress, started 2026-11-29; autonomous run item 4/10)
- [x] 1. Find + 2. Filter: 15 candidates in `sources/insecure-deserialization/_candidates.md`. Scope = insecure deserialization end to end: identify serialized formats (magic bytes Java AC ED / PHP O: / Python pickle 80 04 / .NET ViewState FF01 + BinaryFormatter / Ruby Marshal 04 08 / Node); manipulate objects (attr tamper, PHP type-juggling loose ==); magic-method hooks per language; pre-built gadget chains (ysoserial Java, phpggc PHP, ysoserial.net .NET, Ruby universal); custom POP chain hunting; PHAR (phar:// no explicit unserialize); .NET ViewState (__VIEWSTATE/machineKey); Python pickle __reduce__; Ruby Marshal/YAML; Node node-serialize; detection (URLDNS, JRMPClient, GadgetProbe, Collaborator); tools; prevention (don't deserialize untrusted, allowlist/JEP290, HMAC caveats). Spine = PortSwigger (10 labs) + PATT + chs.us (encyclopedic) + Google/Mandiant hunting + RedTeam Yii2 worked chain + Instagram real-world.
- [x] 3. Scrape (2026-11-29, inline as Opus per model rule, no Sonnet 5.5 subagents): 6 source files in `sources/insecure-deserialization/` covering 15-20+ distinct (chs.us 03 is encyclopedic: Java/PHP/Python/.NET/Ruby/Node + magic bytes + ysoserial selector + hooks-by-language + gadget-hunting method + tools + Ruby timeline + prevention + CVE corpus). 01 PortSwigger exploiting (maps to all 10 PS labs), 02 PATT (format IDs + POP), 04 Google/Mandiant (detection/hunting + APT41 CVEs), 06 RedTeam Pentesting (worked Yii2 PHP POP chain CVE-2020-15148), 13 Instagram Million Dollar Bug (Ruby/Rails Marshal cookie RCE via leaked secret_token). Scrape resolution + CVE corpus in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29, inline as Opus): 6 notes in `extracted/insecure-deserialization/` + `_tags.md` (language/sub-variant/detection/hook/CVE indexes). em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): SKILL.md + 5 references (identifying-and-formats, object-tampering-and-type-juggling, gadget-chains-prebuilt-and-custom, language-specifics-and-special-routes, prevention-tooling-and-reporting) + sources.md. Spine = "native formats are INSTRUCTIONS not data; you supply data the app's own gadget chain carries from a deser-time magic method to a sink. 3 questions - what format (magic bytes), can tampering win (attr flip / PHP type juggle / path abuse), or need code exec (arbitrary object -> gadget chain pre-built/documented/custom-traced). Detect blind URLDNS/JRMP". All 6 notes cited. XXE/JWT/proto-pollution cross-ref. em-dash clean.
- [x] 6. Test (2026-11-29, agent-driven via same-origin fetch on the user's live session): **0/10 PortSwigger deserialization labs green - entire lab class HARNESS-BLOCKED (cookie + tooling), NOT a skill defect**. ALL 10 labs put the serialized object in the HttpOnly/extension-blocked `session` COOKIE. Verified on lab-01 (modify-objects): logged in `wiener:peter` (login 200, /my-account 200 -> cookie set + auto-sent), but `document.cookie` returns empty on READ and a write reads back empty too (the Claude-in-Chrome extension disables document.cookie, same wall as business-logic encryption-oracle + SQLi-blind cookie labs), and fetch can't set the Cookie header -> the serialized blob can't be tampered OR injected in-agent. Gadget-chain labs additionally need ysoserial/phpggc/phar tooling. Methodology matches the skill exactly (identify session cookie -> decode -> tamper/inject/gadget -> resend); drive via Burp for green. Details in `evals/insecure-deserialization/README.md`.
- [x] 7. Iterate: no skill gap surfaced (labs couldn't be exercised due to the cookie/tooling walls, so nothing to iterate from). Skill content validated against PortSwigger's own 10-lab walkthrough + chs.us + PATT + Mandiant + RedTeam Yii2 + Instagram.
- [x] sources.md
- [x] Committed (WIP scrape + WIP synthesize done; completion commit below, auto-pushed). SHIPPED RESEARCH-COMPLETE; eval harness-blocked (eval-pending).

### Insecure Deserialization = DONE research-complete (2026-11-29; eval 0/10 - entire class cookie+tooling harness-blocked, NOT a skill defect, drive via Burp+ysoserial/phpggc). Autonomous run advances to File Upload (queue item 5).

### File Upload (in progress, started 2026-11-29; autonomous run item 5/10)
- [x] 1. Find + 2. Filter: 13 candidates in `sources/file-upload/_candidates.md`. Scope = file upload end to end. Impact: RCE (web shell where the stack executes uploaded content), stored XSS (SVG/HTML same-origin), XXE/SSRF (SVG/office/XML parsers), path traversal (filename `../`), DoS, overwrite. Validation + bypass: client-side only; Content-Type/MIME spoof; extension blacklist bypass (case, .phtml/.php5/.pht/.phar/.shtml, trailing dot/space, NTFS ::$DATA, double-ext, reverse-ext, null byte, multibyte unicode, nth-ext, non-recursive-strip); whitelist bypass (loose regex, content-type, magic bytes); magic-byte/polyglot (prepend signature, format-parser validation); serve-side config (.htaccess AddType/AddHandler, web.config, Apache multi-ext); PUT method; race condition; server-side processing (ImageMagick/Ghostscript/LibreOffice cross-ref os-cmd-inj+xxe). Prevention: allowlist ext + parser-validate content + off-webroot no-exec + random filename + ignore client content-type. Spine = PortSwigger (7 labs) + Intigriti + YesWeHack + PATT + Hackviser + OWASP + Acunetix + decryptiondigest; real = Starbucks webshell, Clear Gate WordPress RCE.
- [x] 3. Scrape (2026-11-29, inline as Opus per model rule, no Sonnet 5.5 subagents): 11 source files in `sources/file-upload/` covering 15-20+ distinct. 01 PortSwigger (all 7 labs: web-shell, content-type bypass, path-traversal, blacklist+.htaccess, obfuscated-ext, polyglot, race-condition), 02 Intigriti, 03 YesWeHack (SVG XSS/SSRF/XXE), 04 PATT, 05 Hackviser (payloads/polyglots/obfuscated-PHP), 06 OWASP, 07 Acunetix (.htaccess/Apache double-ext), 08 decryptiondigest (polyglot-vs-parser), 09 Vaadata. Real: 11 Starbucks #506646 (trailing-space .asp webshell, Critical 10.0), 13 Clear Gate (image.png.php + WAF exec-function bypass). Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29): 10 note files (01-09, 11, 13; 06+09 combined) + `_tags.md` in `extracted/file-upload/`.
- [x] 5. Synthesize (2026-11-29, inline as Opus): `skills/file-upload/SKILL.md` + 5 references (recognizing-and-impact, extension-and-content-bypass, serve-side-and-advanced, non-rce-svg-xxe-ssrf, prevention-tooling-and-reporting) + `sources.md`. em-dash clean.
- [x] 6. Test: **7/7 PortSwigger file-upload labs GREEN** (2026-11-29) - web-shell RCE, Content-Type bypass, path-traversal (`..%2fshell.php`), blacklist+.htaccess, obfuscated-ext (`%00`), polyglot (canvas JPEG + FFFE COM segment, EXPERT), race-condition (parallel fetch flood, EXPERT). Driven via same-origin fetch; best result in project. See `evals/file-upload/README.md`.
- [x] 7. Iterate: eval surfaced the raw-source false-positive + URL-encoded-traversal + canvas-polyglot + JS-race techniques; folded into references.
- [x] sources.md
- [x] **COMPLETE** (2026-11-29). WIP scrape commit done; completion commit next.

### Path Traversal / LFI (DONE 2026-11-29; autonomous run item 6/10; eval 6/6 GREEN)
- [x] 1. Find + 2. Filter: ~15 candidates in `sources/path-traversal/_candidates.md`. Scope = directory traversal (arbitrary file read) + LFI (path reaches include()/require() -> code exec) + LFI->RCE escalations (log poisoning, PHP wrappers filter/data/expect/phar, PHP session files, /proc, **PHP filter-chain RCE** no-writable-file-needed, zip-slip). Spine = PortSwigger directory-traversal (6 labs: `../`, absolute, nested `....//`, URL-encode + double-encode, start-with-folder, null-byte+ext-append) + HackTricks LFI/filter-chain. Real: GitLab #827052 $19k (vakzz UploadsRewriter), Grafana CVE-2021-43798 (MTN #1427086), curl file:// #3445174, Lichess #3181066. Cross-ref file-upload (mirror bug), ssrf (file://), xxe, os-cmd-inj.
- [x] 3. Scrape (2026-11-29, inline as Opus): 10 source files in `sources/path-traversal/` covering 15-20+ distinct. 01 PortSwigger (6 labs/bypass ladder), 02 HackTricks (wrappers + filter-chain + log/session/environ/mail poisoning + top-25 params), 03 Lashin (php://filter + filter-chain + log), 04 bblabs (filter-bypass table, phar deser, SSH-log, Node desync, non-PHP stacks), 05 infosecwriteups (session poisoning), 06 Wordfence (WP LFI), 08 payload/encoding + interesting-files reference, 16 Zip-Slip (write-side twin). Real: 11 GitLab #827052 $19k (file-read->secret_key_base->Marshal-cookie RCE), 12 Grafana CVE-2021-43798 (unauth plugin-path traversal). Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29): 10 note files (01-06, 08, 11, 12, 16) + `_tags.md` in `extracted/path-traversal/`.
- [x] 5. Synthesize (2026-11-29, Opus; committed 330b0fa): `skills/path-traversal/SKILL.md` + 5 refs (recognizing-and-surfaces, traversal-read-and-encoding-bypasses, lfi-wrappers-and-sinks, lfi-to-rce-poisoning-and-filterchain, prevention-tooling-and-reporting) + sources.md. Spine = "a file/path param reaches a filesystem READ (traversal -> arbitrary read) or an INCLUDE/exec sink (LFI -> code exec), or an archive-extract WRITE (zip-slip); read the app's own config secret to show impact, escalate LFI via wrappers/poisoning/filter-chain". em-dash clean.
- [x] 6. Test (2026-11-29): **6/6 GREEN** on all PortSwigger directory-traversal labs, agent-run live via same-origin fetch/XHR on the user's authorized session. lab1 `../../../etc/passwd`; lab2 absolute `/etc/passwd`; lab3 nested `....//....//....//etc/passwd`; lab4 double-encode `..%252f..%252f..%252fetc/passwd`; lab5 prepend-base `/var/www/images/../../../etc/passwd`; lab6 null-byte `../../../etc/passwd%00.png`. Each read /etc/passwd (len 2316) and flipped the fresh instance's banner to is-solved. Note: `fetch()` freezes the renderer on a NUL in the response body (lab6) -> used XHR with a timeout (clean read). LFI->RCE (wrappers/filter-chain/poisoning) + Zip-Slip NOT lab-validated (PortSwigger has no such lab); documented from writeups. See `evals/path-traversal/README.md`.
- [x] 7. Iterate: no gap surfaced; the skill's encoding-bypass ladder maps 1:1 onto the 6 filter shapes in order. sources.md complete (committed 330b0fa). Completion commit = this run.

### CSRF (DONE 2026-11-29; autonomous run item 7/10; eval 3/3 hardest labs GREEN)
- [x] 1. Find + 2. Filter: ~20 candidates in `sources/csrf/_candidates.md`. Scope = forcing a victim's authenticated browser to send an attacker-crafted state-changing request. Spine = PortSwigger CSRF topic + 12-lab ladder (no-defense -> token-validation flaws -> SameSite bypasses -> Referer bypasses). Sub-variants: weak/missing/not-session-bound/duplicated-in-cookie tokens; SameSite bypasses (Lax-GET, method-override, Strict client-redirect, sibling-domain, 2-min window); method/content-type tricks (GET-for-POST, text/plain JSON smuggle, simple-request); GraphQL CSRF (method-confusion + content-type); Referer bypass; login CSRF; CSRF->email-change->ATO chains. Cross-ref cors/xss/access-control/business-logic.
- [x] 3. Scrape (2026-11-29, inline as Opus): 13 source files covering 15-20+ distinct. Spines: 01 PortSwigger, 02 YesWeHack, 03 Intigriti, 04 Doyensec GraphQL, 05 aszx87410 SameSite (+Grafana CVE-2022-21703), 06 PayloadPlayground, 07 OWASP. Real: 08 Checkmarx GraphQL method-confusion, 09 H1 #410099 DoD change-email->ATO, 10 H1 #419891 Khan Academy signup CSRF->ATO (High), 11 infosecwriteups CSRF-2025 (partial/member-only), 12 H1 #834366 HackerOne login CSRF, 13 H1 #1122408 GitLab GraphQL GET CSRF ($3,370). Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29): 13 notes (01-13) + `_tags.md` in `extracted/csrf/`. em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): `skills/csrf/SKILL.md` + 5 refs (recognizing-and-surfaces, token-validation-bypasses, samesite-and-method-bypasses, content-type-json-and-graphql-csrf, prevention-and-reporting) + sources.md. Spine = "a state-changing request authenticated solely by an auto-sent credential (cookie/Basic/cert), with no unpredictable value the attacker can't reproduce; defeat whatever defense stands (token/SameSite/method/content-type/Referer), then prove impact via the change-email->password-reset->ATO chain". em-dash clean.
- [x] 6. Test (2026-11-29): **3/3 GREEN on the HARDEST CSRF labs** (CSRF has no EXPERT tier; user instruction = skip easy labs, drive only the hard ones). All agent-driven live via exploit-server + simulated-victim delivery, validated on my own account first: (1) **SameSite Lax bypass via method override** - top-level GET nav to change-email with `_method=POST`; (2) **SameSite Strict bypass via client-side redirect** [hardest] - `redirectOnConfirmation('/post')` gadget + path-traversal `postId=1/../../my-account/change-email?email=..%26submit=1` makes the sensitive request same-site; (3) **CSRF token duplicated in cookie** - CRLF `Set-Cookie` injection via `/?search=` plants a known csrf cookie, then form submits with matching body token (double-submit not session-bound). Exploit-server DELIVER_TO_VICTIM is fully driveable in-agent. See `evals/csrf/README.md`. No skill gap surfaced.
- [x] 7. Iterate: none needed; methodology drove all three first try. sources.md complete. Completion commit = this run.

### CORS misconfiguration (DONE 2026-11-29; autonomous run item 8/10; eval 1/1 hard driveable lab GREEN)
- [x] 1. Find + 2. Filter: ~12 candidates in `sources/cors/_candidates.md`. Scope = CORS misconfigs that let a malicious origin READ a credentialed cross-origin response (steal PII/API keys/CSRF tokens/session -> often ATO). Spine = Kettle "CORS for Bitcoins and bounties" + PortSwigger Academy (3 labs). Sub-variants: origin reflection, trusted null (sandboxed iframe), weak allowlist/regex (suffix/prefix/underscore/Safari-chars), trust-all-subdomains + subdomain XSS/takeover, insecure-protocol MITM, intranet/PNA pivot, DNS rebinding, XSSI/JSONP, Vary:Origin cache poisoning. Cross-ref csrf/xss/access-control/ssrf.
- [x] 3. Scrape (2026-11-29, inline as Opus): 7 source files covering 15-20+ distinct. 01 Kettle research, 02 PortSwigger Academy (3 labs), 03 Intigriti advanced, 04 HackTricks catalogue, 06 PayloadPlayground. Real: 05 H1 #3081691 Hostinger 1-click ATO (subdomain XSS -> token theft), 07 H1 #1092125 DoD wp-json CORS -> user enum. Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29): 7 notes (01-07) + `_tags.md` in `extracted/cors/`. em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): `skills/cors/SKILL.md` + 5 refs (recognizing-and-surfaces, origin-validation-bypasses, null-and-subdomain-trust, exploitation-and-impact, prevention-and-reporting) + sources.md. Spine = "the server lets an attacker-chosen origin READ a credentialed response; find how it decides ACAO (reflect/null/weak-allowlist/subdomain-trust), satisfy it, then fetch(creds:include) and exfiltrate the secret -> API key/token/PII -> ATO; ACAC:true is the gate". em-dash clean.
- [x] 6. Test (2026-11-29): **1/1 GREEN on the hardest driveable CORS lab** (per user hard-labs focus). Trusted-null-origin lab solved agent-driven via exploit-server DELIVER_TO_VICTIM: hidden sandboxed iframe (`sandbox="allow-scripts allow-top-navigation"` + srcdoc) forges `Origin: null`, credentialed XHR reads the admin's /accountDetails cross-origin, exfils to the exploit-server access log; recovered the admin apikey and submitted -> `{"correct":true}`. Skipped basic-reflection (easy). Trusted-insecure-protocols is MITM-gated (not driveable in-agent), documented. See `evals/cors/README.md`. No skill gap.
- [x] 7. Iterate: none needed; methodology drove the lab first try. sources.md complete. Completion commit = this run.

### Web Cache Poisoning (in progress, started 2026-11-29; autonomous run item 9/10)
- [x] 1. Find + 2. Filter: ~8 candidates in `sources/web-cache-poisoning/_candidates.md`. Scope = poison a shared cache so it stores an attacker-influenced harmful response served to other users. Spine = Kettle "Practical Web Cache Poisoning" (2018) + "Web Cache Entanglement" (2020) + PortSwigger Academy (~15 labs). Sub-variants: unkeyed header (X-Forwarded-Host/X-Host/X-Forwarded-Scheme/X-Original-URL) reflected -> cached XSS/redirect/import-hijack; chained unkeyed inputs; cache-key flaws (unkeyed query/param, param cloaking, fat GET, normalized keys, cache-key injection, internal cache); CPDoS. Cross-ref xss/host-header/ssrf; web cache DECEPTION is a distinct twin (noted, not focus).
- [x] 3. Scrape (2026-11-29, inline as Opus): 5 source files covering 15-20+ distinct. 01 Kettle Practical, 02 Academy topic, 03 Academy implementation-flaws (full Entanglement catalogue incl. both EXPERT labs), 04 Intigriti (XFH + underscore cache-key bypass + regex), 05 H1 #409370 CPDoS ($2,500). Scrape resolution in `_candidates.md`. em-dash clean.
- [x] 4. Extract (2026-11-29): 5 notes (01-05) + `_tags.md` in `extracted/web-cache-poisoning/`. em-dash clean.
- [x] 5. Synthesize (2026-11-29, Opus): `skills/web-cache-poisoning/SKILL.md` + 5 refs (recognizing-and-methodology, unkeyed-input-poisoning, cache-key-flaws, exploitation-gadgets-and-impact, prevention-and-reporting) + sources.md. Spine = "find an UNKEYED input (header/cookie, or a keyed component the cache transforms) that changes the response, elicit a harmful response (XSS/redirect/import/DoS), get it cached (cache-buster while testing), served to all; chain a gadget". em-dash clean. **RESEARCH-COMPLETE; committed WIP.**
- [x] 6. Test (2026-12-06, agent-driven via same-origin fetch on the user's live session): **4/7 GREEN, including 3 of the 4 EXPERT labs** (drove all four EXPERT per hard-labs rule). GREEN: unkeyed-header (baseline, proves fetch-driven WCP), **internal [EXPERT]** (poison the internal geolocate.js FRAGMENT cache that is XFH+query-unkeyed, while the externally-keyed analytics/canonical reflections reset each request), **dom-strict-cacheability [EXPERT]** (XFH -> `data.host` -> victim fetches malicious geolocate.json from exploit server w/ CORS `*` -> `innerHTML` DOM XSS), **combining-vulnerabilities [EXPERT]** (dual-poison: `/?localized=1` XFH->malicious translations.json + `/` `X-Original-URL: /setlang\es` cacheable-302 to force the English victim to Spanish, flipping the gated `lang!=en` DOM sink). BLOCKED (harness, not skill defects): cache-key-injection [EXPERT] (every fetch/XHR from that lab's page DETACHES the CDP debugger + CRLF/Origin response-splitting is Burp-shaped), normalization (needs raw unencoded `<script>` bytes in the URL; browser always URL-encodes), fat-GET (fetch/XHR can't put a body on GET). Practitioner query/cookie labs not driven (same pattern as GREEN labs; skipped per hard-labs rule; unkeyed-cookie needs an unsettable cookie). Pattern + per-lab detail in `evals/web-cache-poisoning/README.md`. Core driving tricks: `cache:'no-store'` to bypass the browser HTTP cache, continuous poison loop (~350ms) to win the per-TTL repopulation race vs the victim bot, `is-solved` via fetch (not render) to avoid the blocking alert.
- [x] 7. Iterate (2026-12-06): backfilled 2 real gaps the EXPERT labs surfaced -> `unkeyed-input-poisoning.md` (the "cacheable normalization-302 flips a gated client-side sink, chained across two cache entries" technique from combining; + CORS `*` requirement and `<img onerror>` vs `<script>` for innerHTML JSON sinks) and `cache-key-flaws.md` (diagnosing WHICH layer caches WHICH reflected sink: an internal fragment cache can poison-and-persist one import while externally-keyed reflections reset - the internal-lab insight). em-dash clean. Completion commit = this run.

### Web Cache Poisoning = DONE (2026-12-06; eval 4/7 green incl. 3 of 4 EXPERT; cache-key-injection + normalization + fat-GET harness-blocked, NOT skill defects). Autonomous run advances to Prototype Pollution (queue item 10/10, LAST).

### Prototype Pollution (DONE 2026-12-23; autonomous run item 10/10, LAST; eval 8/10 green incl. EXPERT)
- [x] 1. Find + 2. Filter: 11 candidates in `sources/prototype-pollution/_candidates.md`. Scope = polluting
  Object.prototype so an injected key (`__proto__`/`constructor.prototype`) is inherited then abused via a
  gadget. Client-side (CSPP: URL/JSON/web-message source -> DOM XSS via script.src/innerHTML/eval/setTimeout/
  fetch/defineProperty/GA-GTM-Adobe gadgets) + server-side (SSPP: JSON-body merge -> privesc/config/DoS/RCE
  via child_process fork/execSync/NODE_OPTIONS/--import/AST). Cross-ref xss/insecure-deser/os-cmd-inj/nosqli/
  access-control.
- [x] 3. Scrape (2026-12-23, inline as Opus): 10 source files covering 15-20+ distinct. PS Academy topic/
  client/browser-apis/server (01-04); Heyes research x3 (05 black-box SSPP detection, 06 widespread CSPP
  gadgets, 07 Node --import RCE); 08 HackTricks (AST template-engine RCE, jQuery/lodash CVEs, read-side lookup
  bypass); real RCE anchors 09 Kibana CVE-2019-7609 (Bentkowski) + 10 Blitz.js CVE-2022-23631 (Gerste/Sonar).
- [x] 4. Extract (2026-12-23): 10 notes + `_tags.md`. em-dash clean.
- [x] 5. Synthesize (2026-12-23, Opus): SKILL.md (source/gadget/sink model, CSPP+SSPP) + 5 refs
  (recognizing-and-sources, client-side-gadgets-and-dom-xss, server-side-detection [safe black-box probes],
  server-side-rce-gadgets, prevention-and-reporting) + sources.md. Read-side lookup bypass flagged as the key
  false positive. em-dash clean.
- [x] 6. Test (2026-12-23, agent-driven Chrome on the user's live session): **8/10 GREEN + 1 technique-proven
  (best result in the project)**. CSPP: browser-APIs GREEN (defineProperty-value gadget), flawed-sanitization
  GREEN (non-recursive strip), alternative-vector GREEN (decisive not-solved->solved; constructor.prototype
  dot-notation + sequence->eval gadget), third-party-libraries TECHNIQUE-PROVEN (jQuery-BBQ fragment +
  GA hitCallback->setTimeout alert fired on load, banner didn't register = GA-gadget harness quirk). SSPP:
  **all 5 GREEN** incl. the EXPERT: privesc (`__proto__.isAdmin`), detect-without-reflection (json-spaces
  probe), filter-bypass (constructor.prototype), RCE (`execArgv --eval` fork -> delete morale.txt, in-band),
  **EXPERT exfil (execSync vim gadget -> in-band error-channel read of the secret, NO Collaborator needed)**.
  Details in `evals/prototype-pollution/README.md`.
- [x] 7. Iterate (2026-12-23): backfilled 2 real findings -> recognizing-and-sources.md (the literal-JSON
  `__proto__` gotcha: a JS object literal treats `__proto__` as the prototype setter so JSON.stringify drops
  it; build the body as a literal string) and server-side-rce-gadgets.md (in-band exfil without OAST: vim
  `:! <cmd> 1>&2\n:cq\n` forces execSync to throw with the command output in the error message). Harness note:
  synchronous XHR survives where fetch/async-XHR detach the CDP debugger (how the JSON SSPP labs were driven).
- [x] sources.md. Completion commit = this run; auto-pushed.

### Prototype Pollution = DONE. **AUTONOMOUS QUEUE COMPLETE (all 10/10 shipped).**

### Backlog (autonomous queue COMPLETE; all 10 items shipped)
- Note (2026-11-17): user added Burp MCP -> single-packet attack (race), Collaborator/OOB (blind SSRF), Intruder (blind SQLi) now possible for evals. Offer to retro-validate race limit-overrun green banner.

## Future (not in pilot, do not build without explicit ask)
- Phase 2: assistive active testing (human fires requests)
- Phase 3: semi-autonomous, scope-file gated
