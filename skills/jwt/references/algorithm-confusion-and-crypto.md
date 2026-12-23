# Algorithm confusion and ECDSA/JWE crypto bugs

## RS256 -> HS256 algorithm (key) confusion
The classic cross-algorithm forge. A library exposes a single `verify(token, key)` that picks the method
from the token's `alg`. The app expects RS256 and always passes the RSA PUBLIC key. If a token arrives
with `alg=HS256`, the library uses that public key as the HMAC secret. The public key is not secret, so
the attacker can produce a matching HMAC.

Steps:
1. Get the server's RSA public key: `/.well-known/jwks.json` (or `/jwks.json`, `/oauth2/jwks`), a TLS
   cert, or derive it (below).
2. Put it in the exact format the server verifies with, byte-identical including newlines (usually X.509
   PEM). Burp JWT Editor: New RSA Key (paste the JWK) -> select PEM -> Decoder: Base64-encode the PEM ->
   New Symmetric Key -> replace `k` with that base64 PEM -> Save.
3. Edit the payload, set `alg` to `HS256`.
4. Sign with HS256 using the public key (PEM) as the HMAC secret.
   ```
   jwt.encode(payload, open("pub.pem","rb").read(), algorithm="HS256")
   ```
Key-format experimentation is often the crux: try X.509/SPKI PEM vs PKCS#1 PEM, with and without a
trailing newline, DER bytes, and the raw cert from `x5c`. If one encoding is rejected, retry the others
(BreachLine: "retry with DER bytes or PEM without the trailing newline"). PortSwigger EXPERT "algorithm
confusion". Real: CVE-2016-5431/CVE-2016-10555, CVE-2025-4692 (python-jose), CVE-2025-27371 (golang-jwt),
CVE-2026-0265 (PAN-OS/GlobalProtect CAS).

## Algorithm confusion with no exposed key (derive from two tokens)
When no public key is published, compute candidate values of the RSA modulus `n` from two captured JWTs:
```
docker run --rm -it portswigger/sig2n <token1> <token2>
# or silentsignal/rsa_sign2n -> jwt_forgery.py
```
It outputs, for each candidate, a Base64 PEM (X.509 and PKCS1) and a forged JWT signed with it. Send each
forged token; exactly one is accepted. Use that key to run the confusion attack. PortSwigger EXPERT
"algorithm confusion with no exposed key".

## ES256 same-nonce private-key recovery
ECDSA signatures use a per-signature random nonce `k`. If the server (or issuer) reuses the same `k`
across two different signed messages, the private key is recoverable with standard ECDSA math from the two
signatures. Then sign arbitrary tokens as the server.

## Psychic signatures (ES256/384/512, CVE-2022-21449)
A flaw in some Java ECDSA verifiers accepted a signature with `r = s = 0` (an all-zero signature) as
valid for ANY message. Forge a token with the target claims and an all-zero ECDSA signature; a vulnerable
server verifies it. This is "the crypto floor", the signature check is broken at the algorithm level, no
key needed.

## JWE-wrapped PlainJWT / public-key auth bypass (pac4j-jwt, CVE-2026-29000)
Some stacks that expect a signed/encrypted token can be fed a JWE that wraps a plaintext (or `none`) JWT,
bypassing the intended public-key authentication. Where a target accepts JWE, test wrapping an unsigned
inner token.

## Why confusion keeps happening
Tim McLean's root-cause point (Auth0, 2015): to verify a token you must first read `alg` from the
unverified header, so the attacker chooses the verification method. The only safe design is to ignore the
token's `alg` and verify with an explicit algorithm + key bound server-side (separate keys per algorithm,
selected by a trusted mapping, never by the token). Everything in this file is a symptom of violating
that.
