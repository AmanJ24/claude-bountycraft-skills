# OAuth / OIDC extracted notes - tag index

## Sub-variant -> notes
- recon (/.well-known/oauth-authorization-server + openid-configuration, map /authorize params): 01, 02, 03
- implicit-flow auth bypass (client trusts unvalidated identity/token POST): 01, 05
- implicit-flow token leakage (fragment in history/Referer/JS/logs): 01, 05, 03
- missing/weak/unvalidated/reusable state -> CSRF / forced profile linking / login CSRF: 01, 03, 05, 07
- redirect_uri validation bypass (prefix/subdir, append, traversal /callback/../, %2f, subdomain/suffix, unanchored regex, localhost., @, discrepancy, duplicate param pollution, response_mode switch): 01, 03, 05, 07, 08
- open-redirect chaining to steal code/token: 01, 05, 08
- proxy-page token steal (web-message/postMessage/XSS/HTML-injection Referer): 01, 03
- account hijacking via redirect_uri (steal code, replay to /callback): 01, 03
- flawed scope validation / scope upgrade (code-exchange or /userinfo): 01, 05
- unverified registration / email-match pre-ATO account linking: 01, 03, 05
- token audience not validated / abusing other apps' tokens (token substitution) -> mass ATO: 03, 04
- access_token exposed to browser -> XSS/session -> upstream-provider mass ATO: 06
- PKCE downgrade / plain-method / not enforced for public clients: 03, 05, 07
- JWT access/id token alg:none & signature issues (cross-ref jwt): 05
- OIDC server-side: dynamic client registration SSRF (logo_uri/jwks_uri/request_uri/sector_identifier_uri), redirect_uri session poisoning (autobinding), webfinger enum/LDAPi: 02
- multi-provider mix-up / cross-provider confusion: 03
- token binding gaps (code/refresh not bound to client, everlasting code, refresh rotation, DPoP/mTLS not enforced): 03
- frontend-only SSO gate spoofing (MSAL/localStorage identity injection): 03
- clickjacking consent / prompt=none interaction bypass: 03
- client-secret disclosure / bruteforce; AWS Cognito: 03
- consent phishing: 07

## Real-world / CVE
- REAL disclosed: 04 Salt Oh-Auth (Grammarly/Vidio/Bukalapak mass ATO, token audience), 06 TruffleSecurity (Mintlify breach, plaintext tokens), 08 Youssef (lab chain, real technique).
- CVEs: CVE-2021-26715 (MITREid Connect logo_uri SSRF), CVE-2021-27582 (MITREid redirect_uri autobinding), + 2025-26 CVE card (07).

## Channel / driveability (for eval)
- in-band, no victim: implicit-flow auth bypass (manipulate own POST) - driveable via curl/browser
- exploit-server + VICTIM BOT: forced linking, redirect_uri code-hijack, open-redirect token steal, proxy-page - driveable ONLY if the victim bot dispatches (it did NOT this session for GraphQL CSRF; same risk here)
- some OIDC server-side (dynamic-reg SSRF) need a reachable internal/OAST target

## PortSwigger lab ladder (eval)
- APPRENTICE: Authentication bypass via OAuth implicit flow
- PRACTITIONER: Forced OAuth profile linking; OAuth account hijacking via redirect_uri; Stealing OAuth access tokens via an open redirect
- EXPERT: Stealing OAuth access tokens via a proxy page
- (+ OpenID Connect sub-topic labs)
