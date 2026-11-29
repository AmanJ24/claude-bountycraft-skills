# CSRF - source candidates (Find + Filter, 2026-11-29; autonomous run item 7/10)

Scope = Cross-Site Request Forgery: forcing a victim's authenticated browser to send a
state-changing request the attacker crafts. Spine = PortSwigger CSRF topic + its 12-lab ladder
(no-defense -> token-validation flaws -> SameSite bypasses -> Referer bypasses). Sub-variants:
- **No defense / weak token** (token absent, token-present-only check, global/static token, token
  not tied to session, token tied to a non-session cookie, token duplicated in cookie / cookieless
  double-submit).
- **SameSite bypasses** (Lax-by-default + method-override / GET; Strict + client-side-redirect
  gadget; Strict + sibling/same-site subdomain; Lax + 2-min cookie-refresh window).
- **Method / content-type tricks** (GET-for-POST, `enctype=text/plain` JSON smuggling, simple-request
  CORS, Flash/307-redirect legacy).
- **GraphQL CSRF** (content-type not validated -> form-encoded or text/plain query).
- **Referer-based defense bypass** (missing-Referer allowed, broken suffix/substring check).
- **Login CSRF** (force victim into attacker's session; auth-token bypass).
- **Impact chains**: CSRF -> change email/security-questions -> password reset -> **account takeover**;
  CSRF + race condition; CSRF -> info disclosure.

Cross-ref: `cors` (SameSite/same-site trust, reflected-origin), `ssrf`, `xss` (XSS defeats CSRF
tokens entirely), `access-control` (state-changing action authz), `business-logic` (CSRF+race).

## Methodology / authoritative spines (reliably public)
1. PortSwigger - CSRF topic (what it is, token delivery, SameSite, Referer) + the 12-lab ladder + SameSite-bypass subsection. https://portswigger.net/web-security/csrf
2. YesWeHack - Ultimate Bug Bounty guide to exploiting CSRF. https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-csrf-vulnerabilities
3. Intigriti - Complete guide to exploiting advanced CSRF (content-type, text/plain JSON). https://www.intigriti.com/researchers/blog/hacking-tools/csrf-a-complete-guide-to-exploiting-advanced-csrf-vulnerabilities
4. OWASP - CSRF Prevention Cheat Sheet (synchronizer token, double-submit, SameSite, custom-header). https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
5. PayloadPlayground - CSRF bypass techniques: defeating SameSite, token validation, Referer, JSON. https://payloadplayground.com/blog/csrf-bypass-techniques-modern-web
6. Doyensec - "That single GraphQL issue you keep missing" (GraphQL CSRF, content-type). https://blog.doyensec.com/2021/05/20/graphql-csrf.html
7. Checkmarx - CSRF attacks on GraphQL APIs (content-type misconfig). https://checkmarx.com/blog/whats-old-becomes-new-again-csrf-attacks-on-graphql-apis/
8. aszx87410 (Beyond XSS) - Same-site cookie, the savior of CSRF? (deep SameSite semantics, site vs origin, lax-by-default two-min window). https://aszx87410.github.io/beyond-xss/en/ch4/same-site-cookie/
9. infosecwriteups - CSRF in 2025: "Solved" But Still Bypassable (Vivek PS). https://infosecwriteups.com/csrf-in-2025-solved-but-still-bypassable-942ca382ab77
10. Medium @ravsau00 - The Modern CSRF Playbook: basic mechanics to SameSite bypasses. https://medium.com/@ravsau00/the-modern-csrf-playbook-from-basic-mechanics-to-samesite-bypasses-c28128e40f46
11. DirectDefense - CSRF in the Age of JSON (text/plain, CORS simple requests). https://www.directdefense.com/csrf-in-the-age-of-json/
12. z3r0-day - SameSite=Strict bypass with a client-side redirect (lab walkthrough). https://z3r0-day.medium.com/samesite-strict-no-problem-bypassing-it-with-a-client-side-redirect-45dbb439addb

## Real disclosed reports (impact anchors; H1 may hit the sign-in wall)
13. H1 #834366 - Login CSRF on hackerone.com (Jobert analysis: Devise param-auth -> login CSRF; auth-token array bypass). https://hackerone.com/reports/834366  [RICH EXCERPT captured]
14. H1 #1122408 - GitLab: CSRF on /api/graphql (bypass existing CSRF check on graphql endpoint). https://hackerone.com/reports/1122408
15. H1 #410099 - DoD: account takeover via CSRF in "Account details" (change email -> password recovery). https://hackerone.com/reports/410099
16. H1 #419891 - Khan Academy: CSRF on /signup/email API -> account takeovers. https://hackerone.com/reports/419891
17. H1 #6910 - IRCCloud: full account takeover using CSRF + password reset (/chat/user-settings). https://hackerone.com/reports/6910
18. H1 #1727221 - Improper CSRF token validation -> access victim's linked accounts (HackerOne). https://hackerone.com/reports/1727221
19. H1 #1086752 - OpenMage: CSRF in changing password after using reset-password link. https://hackerone.com/reports/1086752
20. Bugcrowd - Full account takeover due to failure to validate CSRF token (accounts.yoyogames.com). https://bugcrowd.com/disclosures/c206f5d2-e2f5-493b-9cb3-c94a00d8106b/full-account-takeover-due-to-failure-to-validate-csrf-token-on-accounts-yoyogames-com-urgent

## Filter decisions
- KEEP all 20; they map onto every PortSwigger lab + GraphQL/login/JSON variants + real ATO impact.
- The 4 SameSite bypass labs + Referer labs are covered by the PortSwigger topic scrape (lab pages
  share the subsection) + z3r0-day (Strict client-redirect) + aszx87410 (SameSite semantics).
- Paywall/wall policy: if an H1 report returns the sign-in page, note it here and continue (user can
  drop into Manual_downloads/ later). Rich excerpts already captured for #13 are usable as backup.
- Target: scrape ~14-16 source files covering 15-20+ distinct techniques (quality over quantity).

## Scrape resolution (Scrape step, 2026-11-29)
13 source files saved covering 15-20+ distinct techniques:
- 01 PortSwigger topic (full lab ladder spine), 02 YesWeHack (POST/GET/stored/login-CSRF+XSS/
  method-override/referer), 03 Intigriti (content-type, text/plain JSON smuggle, method, token
  tests, referer), 04 Doyensec GraphQL CSRF (+XS-Search), 05 aszx87410 SameSite deep-dive
  (+Grafana CVE-2022-21703 text/plain;application/json + 2-min window), 06 PayloadPlayground
  (modern bypass matrix, JSON, multi-step, clickjacking), 07 OWASP prevention cheat sheet.
- Real anchors: 08 Checkmarx GraphQL method-confusion (GitHub HEAD-as-POST, GitLab GET bypass),
  09 H1 #410099 DoD change-email->ATO, 10 H1 #419891 Khan Academy signup-email CSRF->ATO (High),
  11 infosecwriteups CSRF-2025 (PARTIAL - member-only, free intro taxonomy only, no paywall bypass),
  12 H1 #834366 HackerOne login CSRF (Devise param-auth + token-array type confusion, Jobert),
  13 H1 #1122408 GitLab GraphQL GET CSRF (X-CSRF-Token bypass via GET, $3,370, 14.0.2).
- NOT scraped: H1 #1727221 (oversized response; redundant with token-validation theme), H1 #6910
  IRCCloud / #1086752 OpenMage / Bugcrowd yoyogames (redundant CSRF->ATO; #410099 + #419891 cover
  it), z3r0-day Medium (500'd; SameSite-Strict client-redirect covered by 01 + 05). All in scope but
  dropped for redundancy/quality-over-quantity (13 >= prior-skill norm).
