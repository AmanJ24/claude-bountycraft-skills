# Extraction: PortSwigger Academy - Algorithm confusion attacks

- Vuln type / sub-variant: Algorithm / key confusion (RS256 -> HS256). Two EXPERT labs: with an exposed public key, and with no exposed key (derive it from two tokens).
- Target type: Apps verifying asymmetric (RS256/ES256) JWTs with a library that exposes a single algorithm-agnostic verify(token, key) and a server that passes a fixed public key, while the library still honours an attacker-set alg=HS256.
- Recon signal: Tokens signed RS256/ES256; a public key available at /jwks.json or /.well-known/jwks.json, or derivable from two captured tokens.
- Root cause: A generic verify() uses the token's alg to decide the verification method. Developers assume it only ever handles RS256 and always pass the RSA public key. If a token arrives with alg=HS256, the library treats the (public, non-secret) RSA public key as an HMAC secret. The attacker knows the public key, so can produce a matching HMAC.
- Exploitation steps:
  1. Obtain the server's public key (jwks.json endpoint, or derive).
  2. Convert it to the exact format the server verifies with (usually X.509 PEM), byte-identical including newlines. In Burp JWT Editor: New RSA Key (paste JWK) -> PEM -> Base64-encode the PEM -> New Symmetric Key -> replace k with the base64 PEM.
  3. Modify the JWT payload and set alg to HS256.
  4. Sign with HS256 using the public key (PEM) as the HMAC secret.
  - No exposed key: run portswigger/sig2n <token1> <token2> (or silentsignal/rsa_sign2n jwt_forgery.py). It computes candidate n values and emits a forged JWT per candidate (X.509 and PKCS1). Send each; only one is accepted; use that key.
- Bypasses used: Key-serialization experimentation (X.509 vs PKCS1 PEM, with/without trailing newline, DER, raw cert in x5c) because every byte must match the server's local copy.
- Impact: Forge arbitrary valid tokens without the secret -> authentication bypass, privesc, ATO.
- Bounty: n/a (reference). Real analogues: CVE-2016-5431/CVE-2016-10555, CVE-2025-4692 python-jose, CVE-2025-27371 golang-jwt.
- One-line lesson: If the server verifies with a key it treats as asymmetric but the library still trusts the token's alg, re-sign with HS256 using the public key as the HMAC secret.
- Prevention: Enforce an explicit algorithm allowlist tied to the key; never let the token's alg select the verification method; separate keys per algorithm keyed by kid.
- Source: PortSwigger Web Security Academy, Algorithm confusion attacks. https://portswigger.net/web-security/jwt/algorithm-confusion
