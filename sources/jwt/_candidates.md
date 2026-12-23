# JWT attacks - source candidates and scrape resolution

Queue 2, Tier 1, skill 1/5. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (10 source files, covering 15-20+ distinct techniques/CVEs)
- 01 PortSwigger Academy JWT topic (methodology + full lab ladder: unverified sig, none alg, weak HMAC secret, jwk/jku/kid header injection) - https://portswigger.net/web-security/jwt
- 02 PortSwigger Academy algorithm confusion (RS256->HS256, deriving public key via sig2n/rsa_sign2n) - https://portswigger.net/web-security/jwt/algorithm-confusion
- 03 AppSec Labs JWT vulnerabilities, test-and-fix per attack - https://appsec-labs.com/jwt-vulnerabilities/
- 04 Vaadata JWT vulnerabilities, attacks, best practices - https://www.vaadata.com/en/blog/jwt-json-web-token-vulnerabilities-common-attacks-and-security-best-practices/
- 05 TrustedSec "Keys to JWT Assessments" deep dive (cheat sheet to deep dive) - https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive
- 06 Jsmon algorithm confusion / jku injection / kid SQLi to ATO + 2025 CVE table - https://blogs.jsmon.sh/jwt-algorithm-confusion-to-account-takeover-rs256-hs256-jku-injection-kid-sqli/
- 07 Auth0 / Tim McLean "Critical vulnerabilities in JWT libraries" (FOUNDATIONAL: none + RSA/HMAC confusion, 2015) - https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/
- 08 HackTricks JWT (full attack catalogue, jwt_tool, kid tricks, jwk/jku/x5u/x5c, ES256 nonce reuse, cross-service relay) - https://hacktricks.wiki/pentesting-web/hacking-jwt-json-web-tokens.html
- 09 BreachLine "JWT Attack Chains" (algorithm confusion + JWKS poisoning chains, detection) - https://breachline.io/research/jwt-attack-chains
- 10 Alvin Ferdiansyah REAL writeup: alg=none auth bypass -> partner-directory enumeration (claims-as-authz) - https://infosecwriteups.com/revisiting-jwt-token-forgery-attack-on-a-recent-bounty-target-bfe4a423f3df (isAccessibleForFree)

## Distinct techniques covered across the 10
alg=none (+ case/type/array variants), signature stripping (empty vs missing third segment), unverified signature, weak HMAC secret (hashcat -m 16500 / jwt_tool -C), RS256->HS256 algorithm confusion (jwks exposed + derive-from-2-tokens sig2n), jwk header injection (embedded self-signed key), jku/x5u SSRF + JWKS spoofing + allowlist bypass (@, ., open-redirect, HPP), x5c cert injection, kid path traversal (/dev/null -> empty secret), kid SQLi / command injection, cross-environment / vendor-default key reuse, claims-as-authorization (IDOR via forged claims), missing exp / replay, ES256 nonce reuse (psychic signatures CVE-2022-21449 context), cross-service token relay / aud confusion. CVEs: CVE-2025-4692 python-jose, CVE-2025-30144 Spring Security JOSE, CVE-2025-27371 golang-jwt.

## Not scraped (coverage already saturated; available if a gap surfaces)
- medium cyber-ninjaaa "$5k bug that forges identity" (Medium member wall risk), masaaki.tech, workos, securelayer7, hackersonlineclub, bachao.ai, daily.dev mirror. All restate the same alg-confusion/none/jku/kid set already covered by 03/05/06/08.

## Paywalled / skipped
- None hit a hard paywall this run. cyber-ninjaaa Medium not attempted (likely member-only); listed, not used.
