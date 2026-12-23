# JWT extracted notes - tag index

## Sub-variant -> notes
- signature not verified (decode vs verify): 01, 03, 04, 05, 07, 08, 10
- alg=none / unsigned token (+ case/type/array variants, signature stripping): 01, 04, 06, 07, 08, 10
- weak HMAC secret brute-force (hashcat -m 16500 / jwt_tool): 01, 03, 05, 06, 08, 10
- RS256 -> HS256 algorithm/key confusion (exposed key): 02, 03, 05, 06, 08, 09, 10
- algorithm confusion with no exposed key (derive via sig2n/rsa_sign2n): 02
- jwk header injection (embedded self-signed key, CVE-2018-0114): 01, 03, 05, 08
- jku / x5u header injection (JWKS spoofing + SSRF oracle): 01, 03, 05, 06, 08, 09
- jku host-allowlist bypass (@, ., open-redirect, HPP, SSRF): 01, 06, 09
- x5c certificate injection: 01, 08
- kid path traversal (/dev/null -> empty secret): 01, 03, 06, 08, 09
- kid SQL injection: 01, 06, 08, 09
- kid OS command injection: 06, 08
- claims-as-authorization / forged-claim IDOR: 01, 10
- missing exp / replay / jti: 08, 03
- aud/iss not pinned -> cross-service + cross-tenant replay: 08, 09
- ES256 same-nonce private-key recovery: 08
- psychic signatures (ES256/384/512 r=s=0, CVE-2022-21449): 08, 09
- JWE-wrapped PlainJWT bypass (pac4j CVE-2026-29000): 08
- cty header pivot to XXE / deserialization: 01, 08
- recover partial JWT from memory / leaked example keys / derive from config: 08

## Channel / confirmation
- in-band (claim tamper accepted, 200 vs 401/500): 01, 03, 10
- verbose validation-error oracle: 10
- OAST callback (jku/x5u fetch, kid blind SQLi time-based): 06, 08, 09
- offline (hashcat secret crack, sig2n key derivation): 01, 02, 06

## Real-world / CVE
- REAL disclosed engagement: 10 (alg=none directory enum)
- foundational disclosure: 07 (Auth0/Tim McLean 2015)
- CVEs: CVE-2016-5431/10555 (RS256->HS256), CVE-2018-0114 (embedded key), CVE-2022-21449 (psychic sigs), CVE-2025-4692 (python-jose), CVE-2025-30144 (Spring JOSE jku), CVE-2025-27371 (golang-jwt), CVE-2026-29000 (pac4j JWE), CVE-2026-0265 (PAN-OS confusion): 06, 08

## Reference / methodology
- 01 PortSwigger topic + lab ladder, 02 PortSwigger confusion, 03 AppSec Labs (per-stack fixes + false positives), 04 Vaadata, 05 TrustedSec (assessment checklist), 06 Jsmon (PoC chains + CVEs), 07 Auth0 (root cause), 08 HackTricks (widest catalogue), 09 BreachLine (chains + replay), 10 Alvin (real).

## PortSwigger lab ladder (for eval)
- APPRENTICE: unverified signature; flawed signature verification (none)
- PRACTITIONER: weak signing key; jwk injection; jku injection; kid path traversal
- EXPERT: algorithm confusion; algorithm confusion with no exposed key
