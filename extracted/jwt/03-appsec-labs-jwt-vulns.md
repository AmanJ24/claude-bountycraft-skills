# Extraction: AppSec Labs - JWT Vulnerabilities, How to Test and Fix

- Vuln type / sub-variant: End-to-end JWT testing methodology (2026) with per-stack fixes and false-positive discipline. Covers signature-not-checked, weak HMAC crack, RS256->HS256, kid traversal + kid SQLi, jwk/jku/x5u header injection, claims/lifetime, token storage.
- Target type: Any JWT-authenticated web app / API; notes where flaws hide (gateways/microservices with inconsistent verification, custom middleware, key rotation).
- Recon signal: Decode the token first. Check jwks locations /jwks.json, /oauth2/jwks, /.well-known/openid-configuration -> jwks_uri.
- Root cause: Inconsistent or absent verification across services; trusting the alg/header; secrets left as defaults; kid used as a path or SQL value.
- Exploitation steps (the step-by-step):
  1. Decode. 2. Is the signature checked at all (tamper a claim, resend). 3. Crack HMAC (hashcat or jwt_tool). 4. Algorithm confusion RS256->HS256 (server public key PEM bytes become the HMAC secret; forge.py signs a chosen header+claims with HS256). 5. Header injection kid/jwk/jku/x5u (embedded jwk carries its own public key; jku points verifier at a hosted key set, watch your server log for the fetch). 6. Claims and lifetime (every service must refuse expired/foreign tokens with 401). 7. Where the token lives (storage: localStorage XSS exposure vs cookie).
- Bypasses used: kid /dev/null -> empty key (note: "" and "\0" pad to the same HMAC key); kid SQL lookup made to return a chosen key; jku host filter via your own hosted set or SSRF.
- Impact: Auth bypass, privesc, ATO; token theft via insecure storage.
- Bounty: n/a (methodology/reference).
- One-line lesson: Test the token end to end: is it verified, with what secret/key, does the header choose the key, and are claims+lifetime+audience enforced by EVERY service.
- Prevention (four stacks): Node jsonwebtoken (algorithms allowlist), PyJWT with key rotation, Java Spring Security resource server, ASP.NET Core. HS256 secret = 32 random CSPRNG bytes per environment in a secret store. Ship a CI regression test that a tampered/none/expired token is rejected.
- False positive: a decoded token that looks modifiable but is actually re-verified and rejected; confirm the server accepts the tamper before reporting.
- Source: AppSec Labs, JWT Vulnerabilities: How to Test and Fix Each Attack. https://appsec-labs.com/jwt-vulnerabilities/
