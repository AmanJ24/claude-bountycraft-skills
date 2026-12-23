# Extraction: HackTricks - JWT Vulnerabilities (full catalogue)

- Vuln type / sub-variant: The widest technique catalogue, including advanced/less-common vectors beyond the PortSwigger ladder: none; RS256->HS256 (CVE-2016-5431/10555); new public key in header / embedded jwk (CVE-2018-0114); JWKS spoofing; kid revealing/traversal/SQLi/OS-injection; x5u/jku/x5c; ES256 same-nonce private-key recovery; ES256/384/512 all-zero "psychic signatures" (CVE-2022-21449); JWE-wrapped PlainJWT / public-key auth bypass (pac4j-jwt CVE-2026-29000); RS256->HS256 passive triage in PAN-OS/GlobalProtect CAS (CVE-2026-0265); jti replay; registered-claim (iss/aud/exp/nbf) abuse; cty pivot to XXE/deser; recover a partial JWT from process memory; published example keys left in deployment; derive secrets from leaked config+DB.
- Target type: Any JWT/JOSE implementation; also JWE and ECDSA-signed tokens; service meshes.
- Recon signal: Quick wins - is the token even checked (tamper without changing the signature); check origin (which service issued it) and duration (exp enforcement); brute-force HMAC; look for leaked/example keys in repos and deployment artifacts.
- Root cause: Same trust-the-header/weak-key family, extended to JWE wrapping, ECDSA signature math, and cross-service relay.
- Exploitation steps (distinct additions):
  - Tamper without modifying: send header.payload with the original signature but changed payload to see if the signature is checked.
  - Embedded public key (CVE-2018-0114): put your public key in the header, sign with the private key.
  - ES256 same-nonce: if two signatures reuse the k nonce, recover the private key.
  - Psychic signatures (CVE-2022-21449): ES256/384/512 with r=s=0 all-zero signature accepted by vulnerable Java (ECDSA verification flaw).
  - JWE-wrapped PlainJWT (pac4j CVE-2026-29000): wrap a plaintext/none JWT in JWE to bypass public-key auth.
  - kid OS injection: kid flows into a shell command.
  - cty header: after bypassing signature, set cty to text/xml or application/x-java-serialized-object to reach XXE/deserialization.
- Bypasses used: none-filter variants; jku/x5u host-allowlist bypass; kid traversal/SQLi/OS-injection; key-serialization variants; JWE wrapping.
- Impact: Auth bypass, privesc, ATO, SSRF (jku/x5u), and RCE pivots (cty -> deser, kid -> OS injection).
- Bounty: n/a (reference), many CVEs cited.
- One-line lesson: Beyond the standard ladder, remember ECDSA math bugs (same-nonce, psychic r=s=0), JWE wrapping bypasses, cross-service relay, and the cty header as a deser/XXE pivot once the signature is defeated.
- Prevention: library updates covering these CVEs; pin algorithm and key source; enforce iss/aud/exp/jti.
- Source: HackTricks, JWT Vulnerabilities (JSON Web Tokens). https://hacktricks.wiki/pentesting-web/hacking-jwt-json-web-tokens.html
