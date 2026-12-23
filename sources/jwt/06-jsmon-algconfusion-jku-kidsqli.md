# JWT Algorithm Confusion to Account Takeover: RS256 to HS256, JKU Injection and kid SQLi

Source URL: https://blogs.jsmon.sh/jwt-algorithm-confusion-to-account-takeover-rs256-hs256-jku-injection-kid-sqli/
Author: Isha Sangpal (Jsmon.sh), 20 May 2026
Scraped: 2026-12-24

---

JWTs are the de facto auth primitive across web apps, microservices, and APIs. Their flexibility, specifically delegated algorithm selection embedded in each token, has repeatedly proven catastrophic. Six critical CVEs affecting widely-deployed JWT libraries were disclosed in 2025, several enabling full account takeover with a single forged token. This covers three weaponizable classes: Algorithm Confusion (RS256 to HS256), JKU header injection, and kid parameter SQL injection.

## JWT internals primer

A JWT has three Base64URL-encoded parts: header, payload, signature, joined by dots. The header declares the signing algorithm. The server should enforce which algorithms are acceptable; the vulnerability arises when it instead trusts the client-supplied alg value.

Example RS256 header has alg RS256, typ JWT, kid "key-2025-01" (key id used to look up the signing key). Payload has sub, role, iat, exp.

Pro-tip: JWTs use Base64URL, not standard Base64. All "+" become "-", all "/" become "_", trailing "=" padding removed. When crafting payloads in a terminal or Python, strip padding or the server rejects the token format before checking the signature.

## Attack 0: the none algorithm acceptance

The spec historically defined a none algorithm for contexts where the token was already verified by other means. If a library is misconfigured to accept it, an attacker strips the signature entirely.

PoC: decode header, change alg RS256 to none; change payload to elevate (role admin); Base64URL-encode both parts and join with a dot leaving the signature blank (note the trailing dot). Example: eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJhZG1pbiJ9.

## Attack 1: algorithm confusion (RS256 to HS256)

Arguably the highest-impact JWT class. Exploits libraries that accept algorithm selection from the token without validating against an allowed list.

Root cause: RS256 is asymmetric (sign with private key, verify with public key). HS256 is symmetric (same secret signs and verifies). When an attacker switches alg to HS256 and signs the token with the server's public RSA key (often publicly accessible), a vulnerable server verifies it using that same public key as the HMAC secret.

PoC (Python): load the server's RSA public key (from /jwks.json or a cert), craft a payload with role admin and a far-future exp, then jwt.encode(payload, pub_key_bytes, algorithm="HS256") using the public key bytes as the HMAC secret. Send as Authorization: Bearer <forged_token>.

## Attack 2: JKU header injection

The jku (JWK Set URL) header tells the server where to fetch public keys for verification. If the app fetches this URL without domain validation, an attacker points it to an attacker-controlled server hosting a custom JWK Set, telling the server which key to use, then signs with the corresponding private key.

Step 1: generate an attacker RSA key pair (openssl genrsa / rsa -pubout), convert the public key to JWK format for hosting (jwt_tool or python-jwcrypto).

Step 2: craft the JWT with headers alg RS256, jku pointing at https://evil.com/.well-known/jwks.json, and kid matching the key in your JWKS; sign the payload (sub admin, role superadmin) with your private key. The server fetches evil.com/jwks.json, finds the attacker's public key, verifies the signature, valid, full ATO.

Bypass variants: even with JKU domain allowlisting, URL-confusion bypasses are common: https://allowed.com.evil.com/, https://allowed.com@evil.com/, SSRF via open redirects on the allowed domain, or HTTP parameter pollution. Always test these.

## Attack 3: kid parameter SQL injection

The kid header is used by the server to look up the correct signing key from a database or key store. When the lookup uses an unsanitized SQL query, it opens the door to SQL injection and ultimately a complete signature bypass. The classic exploit injects SQL that forces the query to return an empty or attacker-controlled string, then signs the JWT using that same value as the HMAC secret, yielding a valid forged token.

Vulnerable pattern: SELECT secret_key FROM signing_keys WHERE kid = '<kid_from_header>'. Attacker injects kid = x' UNION SELECT 'attacker_secret'-- - so the query returns a known secret.

PoC: set the malicious kid, header alg HS256 + kid, payload role admin, and sign with the injected value ("pwned_secret") as the HMAC secret.

Null-byte and path-traversal variants: in file-based key stores, kid is sometimes used to build a path /keys/<kid>.pem. Inject kid "../../dev/null" to make the server read an empty file, then sign the JWT with an empty string as the secret.

## Discovery methodology

1. Intercept and decode every JWT (Burp JWT Editor or jwt_tool). Look for alg, kid, jku, x5u.
2. Check algorithm flexibility: swap alg to none, HS256, HS384, RS256 and observe responses. A 200 with a different alg is likely vulnerable. jwt_tool -X a automates confusion testing.
3. Test jku/x5u: point them at Collaborator/interactsh; fire the token and check for outbound HTTP. Callbacks confirm SSRF/injection.
4. Fuzz kid: SQLi payloads (single quote, UNION SELECT, time-based '; WAITFOR DELAY '0:0:5'-- -), path traversal ../../etc/passwd, ../../dev/null.
5. Check for public-key exposure: /.well-known/jwks.json, /oauth/.well-known/openid-configuration, /api/v1/jwks. If the RSA public key is accessible, attempt RS256 to HS256 confusion.
6. Verify library versions against the 2025 CVE list.

Key tools:
- jwt_tool: -X a (algorithm confusion), -X s (JWKS spoof / JKU injection), -I -pc role -pv admin (payload inject).
- Burp JWT Editor: right-click token, Attack, Embedded JWK / JWKS Spoof.
- hashcat -a 0 -m 16500 <jwt> wordlist (crack weak HS256 secrets).

## 2025 CVE reference
- CVE-2025-4692 python-jose <= 3.3.0, algorithm confusion, 9.1 critical, full ATO via RS256 to HS256.
- CVE-2025-30144 Spring Security JOSE, JKU injection / SSRF, 8.8 high.
- CVE-2025-27371 golang-jwt/jwt v4, algorithm confusion, 8.5 high, privesc.

## Remediation
1. Enforce algorithm server-side: jwt.decode(token, public_key, algorithms=["RS256"], options verify_exp) with a strict allowlist, never include none or HS256 alongside RS256.
2. Disable jku/x5u processing: hardcode the signing key, never fetch from a token-supplied URL; if using a JWKS endpoint, validate against a strict allowlist.
3. Parameterize the kid DB lookup (parameterized query, not string interpolation); also validate kid against a strict allowlist / UUID format.

Baseline checklist: hardcode allowed algorithms (never read from the token); reject alg none unconditionally; internal key map keyed by kid, no dynamic URL fetching; validate/sanitize kid; rotate signing keys; short token lifetimes (<15 min for sensitive contexts).

References include PortSwigger JWT, the listed 2025 CVEs, ticarpi/jwt_tool, RFC 7519, Auth0 "Critical vulnerabilities in JSON Web Token libraries", HackTricks JWT.
