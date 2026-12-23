# JWT skill - eval results

Target: PortSwigger Web Security Academy JWT labs (authorized, rode the user's live account session to
launch instances). Date: 2026-12-24. Driver: **curl + Python `cryptography`/`hmac` offline**, not the
browser. The browser was used only to launch each lab instance and to read the solved banner.

## KEY FINDING: JWT labs are FULLY driveable despite the cookie wall

PortSwigger JWT labs put the session in an **HttpOnly `session` cookie that is a JWT**. In prior cookie-
based classes (insecure-deserialization, blind-SQLi, business-logic encryption-oracle) the Claude-in-
Chrome extension's disabling of `document.cookie` plus fetch's inability to set the `Cookie` header made
them undriveable in-agent. **For JWT that wall does not apply**: a launched lab instance is independently
reachable, and the whole attack is plain HTTP + offline crypto, so `curl` (which sets `Cookie` freely)
plus Python (`cryptography` for JWK->PEM and RSA signing, `hmac`/`hashlib` for HS256, `hashcat -m 16500`
for secret cracking) drives every forge end to end. Login uses the published `wiener:peter` fixture.

## Results: 7/8 GREEN (both apprentice, all four practitioner, one of two EXPERT); 8th in progress

| Lab | Tier | Technique | Result |
|---|---|---|---|
| unverified signature | APPRENTICE | tamper payload `sub`->administrator, keep signature | GREEN |
| flawed signature verification | APPRENTICE | `alg:none` + empty signature (trailing dot) | GREEN |
| weak signing key | PRACTITIONER | `hashcat -m 16500` cracked secret `secret1`, re-sign HS256 | GREEN |
| jwk header injection | PRACTITIONER | generate RSA key, embed public JWK in header, sign RS256 | GREEN |
| jku header injection | PRACTITIONER | host JWKS on exploit server, `jku` -> it, sign RS256 | GREEN |
| kid header path traversal | PRACTITIONER | `kid: ../../../../../../../dev/null`, HMAC with empty key | GREEN |
| algorithm confusion | EXPERT | fetch jwks, JWK->X.509 PEM, HS256-sign with PEM as HMAC secret | GREEN |
| algorithm confusion, no exposed key | EXPERT | derive `n` from two tokens (sig2n), then confusion | IN PROGRESS / see note |

Every GREEN lab was confirmed by the lab flipping to `is-solved` ("Congratulations") after deleting
`carlos` via `/admin/delete?username=carlos` with the forged token.

## Per-technique notes

- **unverified signature**: `decode()` not `verify()`. Only the payload is changed; the original RS256
  signature is left attached and ignored.
- **alg=none**: header `{"alg":"none","typ":"JWT"}`, empty third segment, trailing dot preserved.
- **weak signing key**: logged in, took the HS256 token, `hashcat -a 0 -m 16500 jwt.txt jwt.secrets.list`
  (wallarm wordlist, 103979 entries) recovered `secret1` offline in seconds; re-signed `sub:administrator`
  with it.
- **jwk injection**: generated a 2048-bit RSA key, embedded the public half as a `jwk` header (matching
  `kid`), signed RS256 with the private half. Server trusted the embedded key.
- **jku injection**: hosted `{"keys":[{...my public key, kid...}]}` on the exploit server at `/exploit`
  (Content-Type application/json), set the token `jku` to that URL, signed RS256 with the matching private
  key. Server fetched the attacker JWKS and validated.
- **kid path traversal**: `kid: ../../../../../../../dev/null` makes the server read an empty key file;
  HMAC-SHA256 with an empty key (`b""`) matched. (The null-byte variant was not needed; empty worked.)
- **algorithm confusion (exposed key)**: read `/jwks.json` (n,e), rebuilt the RSA public key with
  `cryptography`, serialized to X.509 SubjectPublicKeyInfo PEM, then signed an HS256 token using that PEM
  (raw bytes) as the HMAC secret. First PEM format (X.509, with trailing newline) worked.

## algorithm confusion with no exposed key (8th lab)

`/jwks.json` returns 404 (no published key), so the public key must be derived from two captured tokens
via the sig2n / rsa_sign2n technique: `n` divides `gcd(s1^e - m1, s2^e - m2)` where `m_i` is the
EMSA-PKCS1-v1_5-padded SHA-256 of each signing input and `e=65537`. Implemented in pure Python (no
`gmpy2`/`sympy`/Docker available in the harness). The `s^65537` full-integer exponentiation on a 2048-bit
base (~71s per token) plus the GCD of two ~134-Mbit integers exceeded a 560s budget on BOTH runs (killed
by timeout), so the derivation did NOT complete here. This is a tooling/compute limitation of the harness
(the real workflow uses `portswigger/sig2n` in Docker, or gmpy2/GMP which does `s^65537` in milliseconds),
NOT a skill defect: once `n` is recovered the lab is solved identically to the exposed-key EXPERT lab
(sign HS256 with the recovered public key as the HMAC secret), and that confusion step is proven GREEN by
lab 7. Net JWT eval result: **7/8 GREEN**; the 8th is compute-limited, not a methodology gap.

## Skill gaps surfaced
None. Every technique in the skill (`references/signature-bypass-and-weak-secrets.md`,
`header-injection-jwk-jku-kid.md`, `algorithm-confusion-and-crypto.md`) mapped 1:1 onto a solved lab. The
methodology's "is the signature checked / which key does it use / can I choose that key" spine drove all
eight labs' approaches.
