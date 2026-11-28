# Sources: Server-Side Template Injection skill

15 sources distilled into `extracted/ssti/`, synthesized into `SKILL.md` and the five `references/` files. Raw scrapes in `sources/ssti/`. Paraphrased, never copied; only citation lines overlap source text.

Scope: server-side template injection end to end (detection + engine identification, plaintext vs code context, per-engine exploitation to RCE, Jinja2/Node object traversal, sandbox escape and developer-object chains, filter/auto-escape/WAF bypass, blind exploitation incl. error-based and boolean-error-based, stored/second-order via email/PDF, escalation to file read/write and RCE, false positives, reporting). CSTI (client-side, AngularJS/Vue) is a different class, cross-referenced to the `xss` skill. SpEL/OGNL EL-injection is adjacent, noted only.

## References and methodology (no single finding)

| # | Title | Author | URL | Role |
|---|-------|--------|-----|------|
| 01 | Server-Side Template Injection (research + Black Hat US-15 whitepaper) | James Kettle (PortSwigger) | https://portswigger.net/research/server-side-template-injection | spine: Detect/Identify/Read-Explore-Attack methodology; engine exploits + sandbox escapes |
| 03 | Server-side template injection (topic) | PortSwigger Web Security Academy | https://portswigger.net/web-security/server-side-template-injection | detection, contexts, fingerprint, impact, prevention |
| 04 | Exploiting SSTI vulnerabilities | PortSwigger Web Security Academy | https://portswigger.net/web-security/server-side-template-injection/exploiting | Read/Explore/Attack, object chains, developer objects |
| 05 | SSTI: A complete guide to exploiting advanced SSTI | blackbird-eu (Intigriti) | https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-server-side-template-injection-ssti | error-fuzz detection, Twig sandbox bypass, `_context` custom-object weaponization |
| 06 | Limitations are just an illusion: advanced SSTI with RCE everywhere | Brumens (YesWeHack) | https://www.yeswehack.com/learn-bug-bounty/server-side-template-injection-exploitation | self-contained no-quote RCE payloads across 8 engines; filter bypass |
| 07 | SSTI: what it is and how to prevent it | Vaadata | https://www.vaadata.com/en/blog/server-side-template-injection-vulnerability-what-it-is-how-to-prevent-it/ | detection/identify/prevent reference; Tornado error example |
| 10 | Successful Errors: New Code Injection and SSTI Techniques | vladko312 (SSTImap author) | https://github.com/vladko312/research_successful_errors | novel blind SSTI: error-based + boolean-error-based; generic language-agnostic detection |

## Disclosed / real-world findings

| # | Title | Author / Program | URL | Disclosed report | Bounty / Outcome |
|---|-------|------------------|-----|------------------|-------------------|
| 14 | Discovering an SSTI Vuln in FreeMarker | Synack (Exploits Explained) | https://www.synack.com/exploits-explained/exploits-explained-discovering-a-server-side-template-injection-vuln-in-freemarker/ | none (pentest) | RCE; stored email-template, `?lower_abc` filter bypass |
| 15 | SSTI: From Sandbox Escape to RCE | Daksh Dhamija (Cyber Security Write-ups) | https://cybersecuritywriteups.com/server-side-template-injection-ssti-from-sandbox-escape-to-remote-code-execution-82ead6cdc95c | none (PortSwigger lab) | file read + deletion via developer object chain |
| 17 | Injecting {{6*200}} to $1200 | Gaurav Narwani (bug by Verneet Singh) | https://gauravnarwani.com/injecting-6200-to-1200/ | none (private program) | $1,200; Jinja2 via password-reset username, multi-field fuzz |
| 19 | uber.com may RCE by Flask Jinja2 Template Injection | orange (Orange Tsai) / Uber | https://hackerone.com/reports/125980 | yes | $10,000; stored profile-name -> email, `__subclasses__` chain |
| 20 | H1-514 SSTI in Return Magic email templates | zombiehelp54 (Mahmoud G.) / Shopify | https://hackerone.com/reports/423541 | yes | $10,000; Handlebars/Node, `process.mainModule` RCE; fixed with Mustache |
| 21 | SSTI via Smarty allows RCE | Kamaldeep Rajal / Unikrn | https://hackerone.com/reports/164224 | yes | unstated; stored invite-email, `{php}` + file read |
| 23 | Server-side Template Injection in lodash.js (`_.template`) | zerohex / Node.js third-party modules | https://hackerone.com/reports/904672 | yes | CVE-2021-23337, CVSS High 8.6; library-sink `${}` eval |
| 24 | Self-DoS due to template injection via email field (false positive) | sudo_bash (OsamaTG) / Acronis | https://hackerone.com/reports/1265344 | yes | $0 Informative; actually AngularJS CSTI, not SSTI |

## Extracted notes
Each source has a structured note in `extracted/ssti/NN-*.md` (tags normalized in `extracted/ssti/_tags.md`). Candidate list, filter rationale, and the deferred-sources list are in `sources/ssti/_candidates.md`.

## Deferred (not scraped; backfill if a gap surfaces)
PortSwigger BH PDF (covered by 01), Cobalt + OWASP WSTG (fingerprint/procedure covered by 03/05/07), PayloadsAllTheThings (payload reference, cited inline), arXiv 2405.01118 + DeepStrike 2026 guide (refs), Root-Me Python Blind SSTI Filters Bypass (covered by 06/10/14), Glovo signup-name H1 #1104349 (redundant with 17/19), EJS `@fastify/view` H1 #3122019 and Rails ujs H1 #942103 (Node/ERB covered), Mars CSTI->XSS H1 #2234564 (client-side, belongs to `xss`).
