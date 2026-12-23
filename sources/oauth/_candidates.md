# OAuth 2.0 / OIDC - source candidates and scrape resolution

Queue 2, Tier 1, skill 3/5. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (8 source files, covering 15-20+ distinct techniques/CVEs)
- 01 PortSwigger Academy OAuth topic (methodology + lab ladder) - https://portswigger.net/web-security/oauth
- 02 PortSwigger Research "Hidden OAuth attack vectors" (Stepankin: SSRF via request_uri, OpenID dynamic registration, JWKS/jku, mix-up) - https://portswigger.net/research/hidden-oauth-attack-vectors
- 03 HackTricks OAuth-to-Account-Takeover (full catalogue: redirect_uri bypasses, state CSRF, response_mode, access_token-for-wrong-app, email-not-verified, account linking) - https://hacktricks.wiki/en/pentesting-web/oauth-to-account-takeover.html
- 04 Salt Labs "Oh-Auth" REAL mass ATO (implicit token/code misuse, missing token validation across Grammarly/Vidio/Bukalapak) - https://salt.security/blog/oh-auth-abusing-oauth-to-take-over-millions-of-accounts
- 05 PayloadPlayground OAuth exploitation (flow table, implicit leakage, state/PKCE bypass, account linking, scope escalation) - https://payloadplayground.com/blog/oauth-vulnerabilities-exploitation
- 06 TruffleSecurity REAL "Mishandled OAuth tokens" (plaintext access_token to browser -> XSS -> mass GitHub ATO; Mintlify breach) - https://trufflesecurity.com/blog/mishandled-oauth-tokens-open-backdoors
- 07 DecryptionDigest OAuth 2.0 security misconfigurations (prevention-oriented, maps flaws) - https://www.decryptiondigest.com/blog/oauth2-security-common-misconfigurations
- 08 Youssef Mohammed REAL lab walkthrough: stealing OAuth access tokens via open redirect (redirect_uri path-traversal + on-site open redirect + implicit-flow fragment) - https://medium.com/@youssefmohammed4015/... (isAccessibleForFree)

## Distinct techniques covered across the 8
redirect_uri validation flaws (exact-match bypass: append/path-traversal /callback/../, %2f, subdomain/suffix/prefix, unanchored regex, localhost, @, data: ), open-redirect chaining to steal code/token, implicit-flow token leakage (fragment in history/Referer/JS/logs), missing/weak/unvalidated/reusable state -> CSRF / forced OAuth account linking, authorization code interception (Referer/log), PKCE downgrade + plain-method, scope escalation, JWT access-token alg:none (cross-ref jwt), pre-authentication account linking / email-matching ATO, email-not-verified trust, access_token-for-wrong-client (token substitution) + missing token-audience validation (Salt Oh-Auth), SSRF via OIDC request_uri / JKU / sector_identifier_uri + OpenID dynamic client registration (Hidden OAuth), OAuth mix-up attack, response_mode/response_type manipulation, plaintext token exposure to browser -> XSS -> mass ATO (TruffleSecurity), SaaS-integration token pivot into GitHub/Azure/Slack.

## Not used (coverage saturated / lower quality / forum noise)
- scribd PDFs, medium @anandhukwes/@paritosh/@dipakkrdas (overlap), securityinfinity, systemweakness, hackernoon Google-OAuth-trick (good but overlaps redirect bypass), researchgate CSRF papers, various OIDC config forum posts. Spec refs (openid.net OIDC Core, RFC 6749/6819, RFC 7636 PKCE) cited within sources.

## Paywalled / skipped
- None hit a hard paywall this run (the two Medium real writeups used were isAccessibleForFree). Member-only candidates were not needed.
