# CSRF skill - sources

13 sources (13 extracted notes in `extracted/csrf/`), synthesized 2026-11-29. Paraphrased, not
copied. Each note links back here.

## Methodology / authoritative spines
1. **PortSwigger - Cross-site request forgery (CSRF) topic** + 12-lab ladder (no-defense; token
   validation depends on method / on token-present / not-tied-to-session / tied-to-non-session-cookie
   / duplicated-in-cookie; SameSite Lax method-override / Strict client-redirect / Strict sibling-
   domain / Lax cookie-refresh; Referer present-only / broken). https://portswigger.net/web-security/csrf
   -> `extracted/csrf/01-portswigger-csrf-topic.md`
2. **YesWeHack - The ultimate Bug Bounty guide to exploiting CSRF** (POST/GET/stored/login-CSRF+XSS,
   method-override, Referer). https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-csrf-vulnerabilities
   -> `02-yeswehack-ultimate-guide.md`
3. **Intigriti (blackbird-eu) - CSRF: a complete guide to exploiting advanced CSRF** (3 conditions,
   content-type/text-plain JSON smuggle, method, token tests, Referer).
   https://www.intigriti.com/researchers/blog/hacking-tools/csrf-a-complete-guide-to-exploiting-advanced-csrf-vulnerabilities
   -> `03-intigriti-advanced-exploitation.md`
4. **Doyensec - That single GraphQL issue that you keep missing** (GraphQL CSRF: content-type, GET
   mutations, state-changing queries, XS-Search). https://blog.doyensec.com/2021/05/20/graphql-csrf.html
   -> `04-doyensec-graphql-csrf.md`
5. **Beyond XSS (Huli / aszx87410) - Same-site cookie, the savior of CSRF?** (SameSite semantics,
   Lax-GET, `_method`, 2-min window, sibling-domain; Grafana CVE-2022-21703 text/plain;application/json).
   https://aszx87410.github.io/beyond-xss/en/ch4/same-site-cookie/ -> `05-aszx87410-samesite-deepdive.md`
6. **PayloadPlayground - CSRF Bypass Techniques: Defeating SameSite, Token Validation, Referer**
   (modern bypass matrix, JSON, multi-step, clickjacking).
   https://payloadplayground.com/blog/csrf-bypass-techniques-modern-web -> `06-payloadplayground-bypass-techniques.md`
7. **OWASP - CSRF Prevention Cheat Sheet** (synchronizer token, signed double-submit, Fetch Metadata,
   custom headers, Origin/Referer + `__Host-`, SameSite, login CSRF, client-side CSRF).
   https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
   -> `07-owasp-prevention-cheatsheet.md`

## Research / real-world anchors
8. **Checkmarx (Ines Martins) - What's Old Becomes New Again: CSRF Attacks on GraphQL APIs** (HTTP
   method/verb confusion; GitHub HEAD-as-POST OAuth bypass; GitLab GET bypass; BatchQL).
   https://checkmarx.com/blog/whats-old-becomes-new-again-csrf-attacks-on-graphql-apis/
   -> `08-checkmarx-graphql-method-confusion.md`
9. **HackerOne #410099 (mik317 / U.S. Dept of Defense)** - change-email CSRF -> password reset ->
   account takeover. https://hackerone.com/reports/410099 -> `09-h1-410099-dod-changeemail-ato.md`
10. **HackerOne #419891 (rlaneth / Khan Academy)** - CSRF on `/signup/email` API (credentialed
    form-urlencoded XHR) -> ATO; High. https://hackerone.com/reports/419891
    -> `10-h1-419891-khanacademy-signup-csrf-ato.md`
11. **InfoSec Write-ups (Vivek PS) - CSRF in 2025: "Solved" But Still Bypassable** (modern failure-
    mode taxonomy: SameSite+CORS, token leak, OAuth state, postMessage, mobile). NOTE: Medium
    member-only; only the free intro used, no paywall bypass.
    https://infosecwriteups.com/csrf-in-2025-solved-but-still-bypassable-942ca382ab77
    -> `11-infosecwriteups-csrf-2025.md`
12. **HackerOne #834366 (what_web; analysis Jobert Abma)** - login CSRF on hackerone.com (Devise
    param-auth; `authenticity_token[]` array type-confusion). https://hackerone.com/reports/834366
    -> `12-h1-834366-hackerone-login-csrf.md`
13. **HackerOne #1122408 (az3z3l / GitLab)** - CSRF on `/api/graphql` via GET (X-CSRF-Token check
    skipped for GET); $3,370; fixed 14.0.2. https://hackerone.com/reports/1122408
    -> `13-h1-1122408-gitlab-graphql-get-csrf.md`

## Notes on coverage
- The full PortSwigger 12-lab ladder maps onto refs: token labs -> `token-validation-bypasses.md`;
  SameSite + Referer labs -> `samesite-and-method-bypasses.md`; content-type/GraphQL -> `content-
  type-json-and-graphql-csrf.md`.
- Cross-referenced skills (own route-in handled there): `cors` (credentialed-fetch response read,
  CORS-enabled JSON CSRF), `xss` (token read by same-origin JS; login-CSRF+XSS chain),
  `access-control` (server-side authz, OAuth state/redirect_uri), `business-logic`/`race-conditions`
  (CSRF + race).
- Dropped for redundancy (all in scope, covered by the above): H1 #6910 IRCCloud, #1086752 OpenMage,
  Bugcrowd yoyogames (further CSRF->ATO), H1 #1727221 (token validation), z3r0-day Medium (Strict
  client-redirect; covered by 01 + 05).
