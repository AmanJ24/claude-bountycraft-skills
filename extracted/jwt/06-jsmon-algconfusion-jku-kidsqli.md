# Extraction: Jsmon - Algorithm Confusion to ATO: RS256->HS256, JKU injection, kid SQLi

- Vuln type / sub-variant: Three weaponized chains with PoC code: algorithm confusion (RS256->HS256), JKU header injection, kid parameter SQL injection. Plus none acceptance. 2025 CVE table.
- Target type: Modern web apps / microservices / APIs using JWT libraries that trust the client-supplied alg or resolve jku/kid unsafely.
- Recon signal: Decode every JWT (look for alg, kid, jku, x5u); enumerate jwks endpoints; check library versions against 2025 CVEs.
- Root cause: Delegated algorithm/key selection embedded in each token and trusted by the server.
- Exploitation steps:
  - none: change alg RS256->none, elevate role, empty signature, trailing dot.
  - Algorithm confusion: jwt.encode(payload{role:admin, far-future exp}, server_public_key_bytes, algorithm="HS256").
  - JKU injection: openssl genrsa; convert public key to JWK; craft header alg RS256 + jku https://evil/.well-known/jwks.json + matching kid; sign with your private key; server fetches your JWKS and validates.
  - kid SQLi: vulnerable SELECT secret_key FROM signing_keys WHERE kid='<kid>'; inject kid=x' UNION SELECT 'pwned_secret'-- - so a known secret is returned; sign HS256 with that value. Null-byte/path variant: kid ../../dev/null -> empty secret.
- Bypasses used: JKU allowlist bypass variants: https://allowed.com.evil.com/, https://allowed.com@evil.com/, SSRF via open redirect on the allowed domain, HTTP parameter pollution. kid SQLi time-based ('; WAITFOR DELAY '0:0:5'-- -) and traversal.
- Impact: Full account takeover from a single forged token.
- Bounty: n/a (research); CVEs listed: CVE-2025-4692 python-jose <=3.3.0 (9.1), CVE-2025-30144 Spring Security JOSE jku/SSRF (8.8), CVE-2025-27371 golang-jwt v4 (8.5).
- One-line lesson: alg, jku, and kid are three distinct forge surfaces; test algorithm swaps, point jku/x5u at your server (also an SSRF oracle), and fuzz kid for SQLi/traversal.
- Discovery tooling: jwt_tool -X a (confusion), -X s (JWKS spoof), -I -pc/-pv (inject); Burp JWT Editor Attack menu; hashcat -m 16500 for weak secrets.
- Prevention: enforce algorithms server-side (allowlist, never none/HS256 for an RS256 app); disable/allowlist jku/x5u; parameterize + allowlist kid.
- Source: Jsmon (Isha Sangpal). https://blogs.jsmon.sh/jwt-algorithm-confusion-to-account-takeover-rs256-hs256-jku-injection-kid-sqli/
