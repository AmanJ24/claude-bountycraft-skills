# OAuth 2.0 / OIDC - sources

8 sources covering 15-20+ distinct techniques/CVEs. Each has a structured note in `extracted/oauth/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, OAuth 2.0 authentication vulnerabilities (topic + lab ladder). https://portswigger.net/web-security/oauth - note 01
2. PortSwigger Research, Hidden OAuth attack vectors (Michael Stepankin) - OIDC server-side SSRF/dynamic-registration/webfinger. https://portswigger.net/research/hidden-oauth-attack-vectors - note 02
3. HackTricks, OAuth to Account Takeover (full catalogue). https://hacktricks.wiki/en/pentesting-web/oauth-to-account-takeover.html - note 03
5. PayloadPlayground, OAuth 2.0 Vulnerabilities: Stealing Tokens and Bypassing Authorization. https://payloadplayground.com/blog/oauth-vulnerabilities-exploitation - note 05
7. DecryptionDigest, OAuth 2.0 Security Misconfigurations. https://www.decryptiondigest.com/blog/oauth2-security-common-misconfigurations - note 07

## Real-world disclosed research / writeups
4. Salt Labs, Oh-Auth - Abusing OAuth to take over millions of accounts (token-audience / token substitution; Grammarly, Vidio, Bukalapak). https://salt.security/blog/oh-auth-abusing-oauth-to-take-over-millions-of-accounts - note 04
6. TruffleSecurity (Joe Leon), Mishandled OAuth Tokens Open Backdoors (plaintext provider tokens -> XSS -> mass GitHub ATO; Mintlify breach). https://trufflesecurity.com/blog/mishandled-oauth-tokens-open-backdoors - note 06
8. Youssef Mohammed, Stealing OAuth access tokens via an open redirect (real lab chain; isAccessibleForFree). https://medium.com/@youssefmohammed4015/stealing-oauth-access-tokens-via-an-open-redirect-c7ab9d35984c - note 08

## Standards / CVEs referenced within the sources
- RFC 6749 (OAuth 2.0), RFC 6819 (threat model), RFC 7636 (PKCE), OpenID Connect Core 1.0; `/.well-known/oauth-authorization-server`, `/.well-known/openid-configuration`, `/.well-known/webfinger`.
- CVE-2021-26715 (MITREid Connect logo_uri SSRF), CVE-2021-27582 (MITREid redirect_uri autobinding), plus a 2025-26 CVE reference card (source 07).

## Not used (coverage saturated / lower quality / forum noise; listed for traceability)
- scribd PDFs, medium @anandhukwes/@paritosh/@dipakkrdas, securityinfinity, systemweakness, hackernoon Google-OAuth-URL-trick, researchgate CSRF papers, and various OIDC self-hosting forum posts.

## Paywalled / skipped
- None used were paywalled (the two Medium real writeups were isAccessibleForFree). No hard paywall encountered this run.
