# JWT attacks - sources

10 sources covering 15-20+ distinct techniques/CVEs. Each has a structured note in `extracted/jwt/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, JWT attacks (topic + 8-lab ladder). https://portswigger.net/web-security/jwt - note 01
2. PortSwigger Web Security Academy, Algorithm confusion attacks. https://portswigger.net/web-security/jwt/algorithm-confusion - note 02
3. AppSec Labs, JWT Vulnerabilities: How to Test and Fix Each Attack (per-stack fixes, false positives). https://appsec-labs.com/jwt-vulnerabilities/ - note 03
4. Vaadata, JWT: Vulnerabilities, Common Attacks and Security Best Practices. https://www.vaadata.com/en/blog/jwt-json-web-token-vulnerabilities-common-attacks-and-security-best-practices/ - note 04
5. TrustedSec, Keys to JWT Assessments - From a Cheat Sheet to a Deep Dive. https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive - note 05
6. Jsmon (Isha Sangpal), JWT Algorithm Confusion to Account Takeover: RS256->HS256, JKU Injection and kid SQLi (+ 2025 CVE table). https://blogs.jsmon.sh/jwt-algorithm-confusion-to-account-takeover-rs256-hs256-jku-injection-kid-sqli/ - note 06
7. Auth0 / Tim McLean, Critical vulnerabilities in JSON Web Token libraries (2015, foundational). https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/ - note 07
8. HackTricks, JWT Vulnerabilities (JSON Web Tokens) - full catalogue incl. ECDSA/JWE bugs. https://hacktricks.wiki/pentesting-web/hacking-jwt-json-web-tokens.html - note 08
9. BreachLine, JWT Attack Chains: Algorithm Confusion and JWKS Poisoning (chains + cross-service replay). https://breachline.io/research/jwt-attack-chains - note 09

## Real-world disclosed writeup
10. Alvin Ferdiansyah, Revisiting JWT Token Forgery Attack on a Recent Bounty Target (alg=none -> partner-directory enumeration; InfoSec Write-ups, isAccessibleForFree). https://infosecwriteups.com/revisiting-jwt-token-forgery-attack-on-a-recent-bounty-target-bfe4a423f3df - note 10

## Standards / tooling referenced within the sources
- RFC 7519 (JWT), RFC 7515 (JWS), RFC 7517 (JWK), RFC 7516 (JWE)
- ticarpi/jwt_tool; PortSwigger JWT Editor extension; portswigger/sig2n and silentsignal/rsa_sign2n; hashcat mode 16500; wallarm/jwt-secrets wordlist
- CVEs cited: CVE-2016-5431/10555, CVE-2017-2800, CVE-2018-0114, CVE-2018-2633, CVE-2022-21449 (psychic signatures), CVE-2025-4692 (python-jose), CVE-2025-30144 (Spring Security JOSE), CVE-2025-27371 (golang-jwt), CVE-2026-0265 (PAN-OS), CVE-2026-29000 (pac4j JWE)

## Not used (coverage saturated; listed for traceability)
- medium.com/@cyber-ninjaaa "$5k bug that forges identity" (likely member-only; not scraped), masaaki.tech, workos.com, securelayer7.net, hackersonlineclub.com, bachao.ai. All restate the alg-confusion/none/jku/kid set already covered above.
