# Extraction: PortSwigger Academy - JWT attacks (topic)

- Vuln type / sub-variant: The full JWT attack taxonomy. Flawed signature verification (decode-not-verify; alg=none), weak HMAC secret brute-force, header-parameter injection (jwk / jku / kid), algorithm confusion. Plus claim tampering (username/isAdmin) as the impact driver.
- Target type: Any app using JWT for authentication, session management, or access control (self-contained client-side token, no server session store).
- Recon signal: A base64url token with three dot-separated parts in a cookie or Authorization: Bearer header; header has alg + often kid/jwk/jku; payload has sub/role/isAdmin/exp. jwt.io to decode. Burp Scanner (2022.5.1+) auto-detects several JWT issues.
- Root cause: The specs (JWS/JWE) are flexible and push implementation choices onto developers, so even battle-hardened libraries get used insecurely. The signature is the only thing protecting self-contained claims; if it is not verified properly, or the secret leaks/guesses, the attacker controls the claims. The server must trust the unverified alg header to even begin verification.
- Exploitation steps (per lab in the ladder):
  1. Unverified signature (APPRENTICE): dev used decode() instead of verify(); just change the payload (e.g. sub to administrator) and the server accepts it.
  2. Flawed signature verification / none (APPRENTICE): set alg to none and leave the signature empty (keep the trailing dot); modify claims. Bypass none filters with case/encoding tricks.
  3. Weak signing key (PRACTITIONER): hashcat -a 0 -m 16500 <jwt> <wordlist> (wallarm jwt.secrets.list). Runs offline/local, fast. Recover secret, re-sign arbitrary claims.
  4. jwk injection (PRACTITIONER): server trusts the key embedded in the jwk header; sign with your own RSA private key, embed the matching public key in jwk (JWT Editor -> Attack -> Embedded JWK sets the matching kid).
  5. jku injection (PRACTITIONER): server fetches the key set from the token's jku URL; host your JWK Set and point jku at it. Bypass domain allowlists with SSRF-style URL parsing tricks.
  6. kid path traversal (PRACTITIONER): kid is used to locate the key file; set kid to ../../../../dev/null (empty file -> empty string key) and sign with an empty secret. kid into a DB lookup is also a SQLi vector.
  7. Algorithm confusion (EXPERT): see note 02.
- Bypasses used: none-filter obfuscation (mixed case, unexpected encoding); jku host-allowlist bypass via URL parsing discrepancies (SSRF techniques); kid directory traversal; kid SQLi. cty header injection to text/xml or application/x-java-serialized-object can pivot to XXE/deserialization once signature is bypassed. x5c self-signed cert injection (CVE-2017-2800, CVE-2018-2633).
- Impact: Authentication bypass, privilege escalation (isAdmin/role), impersonation, full account takeover; whole-site compromise since JWT underpins auth.
- Bounty: n/a (reference).
- One-line lesson: A self-contained token is only as trustworthy as its signature check; every place the server decides how/which key to verify (alg, jwk, jku, kid, x5c) is attacker-influenced and a potential forge.
- Prevention: up-to-date library; robust signature verification accounting for unexpected algorithms; strict jku host allowlist; kid not vulnerable to traversal/SQLi; set exp; avoid tokens in URLs; include aud; allow server-side revocation.
- Source: PortSwigger Web Security Academy, JWT attacks (topic). https://portswigger.net/web-security/jwt
