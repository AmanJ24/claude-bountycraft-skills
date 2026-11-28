# SSTI: candidate writeups (Find + Filter)

Find/Filter done 2026-11-28. Scope: Server-Side Template Injection end to end. Sub-variants to cover:
- **Detect/identify:** polyglot probe (`${{<%[%'"}}%\`), `{{7*7}}`/`${7*7}`/`<%= 7*7 %>`, the plaintext-vs-code distinction, the engine-fingerprint decision tree (`{{7*'7'}}` -> 49 Twig / 7777777 Jinja2), error-message fingerprinting.
- **Engine-specific exploitation:** Jinja2/Mako/Tornado (Python), Twig/Smarty/Blade (PHP), FreeMarker/Velocity/Groovy/Pebble (Java), ERB/Slim/Haml (Ruby), Handlebars/EJS/lodash/Pug (Node), Razor (.NET), Go `text/template` vs `html/template`.
- **Jinja2 object traversal:** `__class__` -> `__mro__`/`__bases__` -> `__subclasses__()` -> `Popen`/`os`; `cycler`/`joiner`/`namespace`/`lipsum`/`get_flashed_messages` globals; `config`/`self` leaks.
- **Sandbox escape:** escaping Jinja2 SandboxedEnvironment, Twig sandbox, attribute/filter restrictions.
- **Filter / WAF bypass:** blocked `__class__`/`_self`/`?new()`/braces; `|attr()`, `request.args` indirection, string concat, `?lower_abc`/`?upper_abc` char-building (FreeMarker), hex/unicode, `{%...%}` statement tags.
- **Blind / OOB SSTI:** no reflected output; prove via time delay, OOB DNS/HTTP (Collaborator), error-based and boolean-error-based blind (novel "Successful Errors" techniques), second-order/stored (email templates, name fields, double-rendering).
- **Impact/escalation:** RCE, arbitrary file read/write, SSRF, env/secret disclosure, internal recon.
- **Context:** where input reaches a template source sink (`render_template_string`, `createTemplate`, `new Template`, `Velocity.evaluate`, `compile`), email/notification templates, PDF/report generators, name/profile fields, CMS theme editors.

Scope boundary: **CSTI** (client-side template injection, AngularJS/Vue sandbox) is a different root cause (runs in the browser), cross-referenced to the `xss` skill, not covered in depth. SSTI->XSS and SSTI reflected-only are noted as lower-impact variants. Expression Language injection (Spring SpEL/OGNL) shares reflection-to-RCE mechanics and is noted as adjacent.

Target: 15 to 25 kept. (24 selected.) Ask before scraping more than ~25 pages in one run.

Status: candidate | keep | drop | scraped

## References / methodology (the spine, reliably public)

| #  | Title | Author / Source | URL | Sub-variant | Status |
|----|-------|-----------------|-----|-------------|--------|
| 01 | Server-Side Template Injection (the foundational research) | James Kettle / PortSwigger Research | https://portswigger.net/research/server-side-template-injection | taxonomy, detect->identify->exploit methodology, polyglot | keep |
| 02 | SSTI: RCE for the modern webapp (Black Hat US-15 whitepaper) | James Kettle / PortSwigger | https://portswigger.net/research/server-side-template-injection (BH PDF) | deep methodology, engine internals, sandbox escape | keep |
| 03 | Server-side template injection (topic + labs) | PortSwigger Web Security Academy | https://portswigger.net/web-security/server-side-template-injection | identify/exploit workflow, engine fingerprint | keep |
| 04 | Exploiting SSTI vulnerabilities (Academy) | PortSwigger Web Security Academy | https://portswigger.net/web-security/server-side-template-injection/exploiting | read/explore/attack, documented-vs-undocumented | keep |
| 05 | SSTI: Advanced Exploitation Guide | Intigriti | https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-server-side-template-injection-ssti | advanced detection + hunting methodology | keep |
| 06 | Advanced server-side template exploitation with RCE everywhere | YesWeHack | https://www.yeswehack.com/learn-bug-bounty/server-side-template-injection-exploitation | Twig blocks, FreeMarker ?lower_abc, Mako, Razor, double-render | keep |
| 07 | SSTI: what it is and how to prevent it | Vaadata | https://www.vaadata.com/en/blog/server-side-template-injection-vulnerability-what-it-is-how-to-prevent-it/ | detection, engine-ID, prevention | keep |
| 08 | A Pentester's Guide to SSTI | Cobalt | https://www.cobalt.io/blog/a-pentesters-guide-to-server-side-template-injection-ssti | fingerprint tree, methodology | keep |
| 09 | Testing for Server-side Template Injection (WSTG) | OWASP WSTG (Y-Security mirror) | https://pentest.y-security.de/Web%20Security%20Testing%20Guide/2025/07-Input_Validation_Testing/18-Testing_for_Server-side_Template_Injection/ | standardized test procedure | keep |
| 10 | Successful Errors: new Code Injection & SSTI techniques (whitepaper) | vladko312 (SSTImap author) | https://github.com/vladko312/research_successful_errors | error-based + boolean-error blind SSTI, universal payloads | keep |
| 11 | PayloadsAllTheThings - SSTI | swisskyrepo | https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection | per-engine payload arsenal reference | keep |
| 12 | The Overlooked Dangers of Template Engines (academic) | arXiv 2405.01118 | https://arxiv.org/html/2405.01118v2 | cross-engine systematic study, sandbox efficacy | candidate (ref, scrape if gap) |
| 13 | SSTI 2026 Guide | DeepStrike | https://deepstrike.io/blog/server-side-template-injection | modern engine table, sink grep, prevention | candidate (ref, scrape if gap) |

## Engine-specific / technique deep-dives (real-world)

| #  | Title | Author / Source | URL | Sub-variant | Status |
|----|-------|-----------------|-----|-------------|--------|
| 14 | Discovering an SSTI in FreeMarker (email templates) | Synack / author | https://www.synack.com/exploits-explained/exploits-explained-discovering-a-server-side-template-injection-vuln-in-freemarker/ | FreeMarker, stored/email, ?lower_abc filter bypass, blind-ish | keep |
| 15 | SSTI: From Sandbox Escape to RCE | cybersecuritywriteups (InfoSec WU) | https://cybersecuritywriteups.com/server-side-template-injection-ssti-from-sandbox-escape-to-remote-code-execution-82ead6cdc95c | sandboxed env mapping -> escape -> RCE | keep (check paywall) |
| 16 | Python Blind SSTI Filters Bypass (challenge solution) | Root-Me | https://www.root-me.org/en/Challenges/Web-Server/Python-Blind-SSTI-Filters-Bypass/Solution-no9261 | Jinja2 blind + filter bypass, char-building | keep |
| 17 | Injecting {{6*200}} to $1200 | Gaurav Narwani | https://gauravnarwani.com/injecting-6200-to-1200/ | real bounty, detection->RCE, Jinja2 | keep |
| 18 | Ten Years of SSTI Disclosures ($4300 in public bounties) | Raj Namdev / MeetCyber (Medium) | https://medium.com/meetcyber/ten-years-of-ssti-disclosures-4-300-in-public-bounties-8d93a8ddc2ff | meta-analysis of all disclosed H1 SSTI, patterns | keep (check paywall) |

## Disclosed HackerOne reports

| #  | Title | Program | URL | Sub-variant | Status |
|----|-------|---------|-----|-------------|--------|
| 19 | uber.com may RCE by Flask Jinja2 Template Injection ($10,000) | Uber / orange | https://hackerone.com/reports/125980 | Jinja2 RCE, angle-bracket -> template, classic | keep |
| 20 | SSTI in Return Magic email templates ($10,000) | Shopify / zombiehelp54 | https://hackerone.com/reports/423541 | stored SSTI via email template editor, RCE-class | keep |
| 21 | SSTI via Smarty allows RCE | Unikrn / (0day mirror) | https://hackerone.com/reports/164224 | Smarty (PHP), file read /etc/passwd -> RCE | keep |
| 22 | SSTI on Name parameter during Sign Up | Glovo | https://hackerone.com/reports/1104349 | input-field SSTI, signup name param, RCE potential | keep |
| 23 | SSTI in lodash.js (`_.template`) | Node third-party modules | https://hackerone.com/reports/904672 | Node/lodash template sink, library-level | keep |
| 24 | Self-DoS via template injection in password-reset email field | Acronis | https://hackerone.com/reports/1265344 | limited-impact / false-positive-ish example (DoS not RCE) | keep (FP example) |

## Deferred / cross-reference (not scraped unless a gap surfaces)
- EJS RCE in @fastify/view (H1 #3122019) - Node EJS sink; redundant with lodash #23 for the Node story, backfill if needed.
- Ruby on Rails ujs test server SSTI (H1 #942103) - ERB; ERB covered by 03/06, backfill if ERB thin.
- Mars CSTI -> Stored XSS (H1 #2234564) - **client-side**, belongs to `xss` skill; cite only as the SSTI/CSTI boundary.
- Santhosh Adiga "Jinja2 deep-dive" (LinkedIn/premium) - paywalled, skip unless user supplies.
- SpEL/OGNL EL-injection - adjacent class (Spring), note as related, don't scrape here.

## Paywall watch
- #15 (cybersecuritywriteups) and #18 (MeetCyber/Medium) may be member-only. If walled, DROP from scrape and ask the user to drop the article into `Manual_downloads/` per the standing rule. Never bypass the paywall.

## Scrape resolution (2026-11-28)
Scraped + written: 15 sources (inline as Opus per model rule, no Sonnet 5.5 subagents). Within the 15-25 target with full sub-variant coverage.
- Methodology spine: 01 Kettle PortSwigger Research (= candidate 02, the research page IS the BH whitepaper), 03 Academy topic, 04 Academy exploiting, 05 Intigriti, 07 Vaadata.
- Engine payloads + filter bypass: 06 YesWeHack (Jinja2/Mako/Twig/Smarty/Blade/Groovy/FreeMarker/Razor, no-quote RCE), 14 Synack FreeMarker (?lower_abc, stored email, test-at-sink).
- Sandbox escape / custom objects: 15 cybersecuritywriteups (PortSwigger custom-exploit lab, user.setAvatar/gdprDelete), 05 Intigriti (_context enum, Twig block/map).
- Blind / error-based (novel): 10 Successful Errors (vladko312; Error-Based + Boolean Error-Based Blind + generic detection, SSTImap).
- Disclosed real RCE: 19 uber Jinja2 $10k (Orange, stored profile-name->email), 20 Shopify Handlebars $10k (email-template editor, Node proto traversal), 21 Unikrn Smarty (invite-email file read + {php}), 23 lodash _.template CVE-2021-23337 (library sink).
- Stored / password-reset: 17 Gaurav Jinja2 $1200 (forgot-password username, multi-field fuzz).
- False positive / limited impact: 24 Acronis (reflected {{math}} = AngularJS CSTI not SSTI -> self-DoS, Informative $0).

Deferred (not scraped, backfill if a gap surfaces): 02 BH PDF (covered by 01), 08 Cobalt + 09 OWASP-WSTG (fingerprint/procedure covered by 03/05/07), 11 PayloadsAllTheThings (payload reference, cited), 12 arXiv + 13 DeepStrike (refs), 16 Root-Me blind-filter (covered by 06/10/14), 22 Glovo signup-name (redundant with 17/19), plus the EJS/Rails/Mars cross-refs.
