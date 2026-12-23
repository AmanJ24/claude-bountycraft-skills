# Extraction: Vaadata - JWT Vulnerabilities, Common Attacks and Best Practices

- Vuln type / sub-variant: Structured overview: signature not verified, none algorithm, weak secret brute-force, JOSE-header parameter injection (jwk/jku/kid), algorithm confusion. Plus JWT structure/generation and pros/cons.
- Target type: JWT-authenticated apps; stateless auth where all data lives client-side in the token.
- Recon signal: JOSE header fields (alg, typ, kid, jwk, jku); payload claims; signature derived from base64url(header).base64url(payload) with the secret.
- Root cause: Over-trust of the self-contained token; signature either unchecked or trusting attacker-controlled algorithm/key hints.
- Exploitation steps: tamper a claim and resend (signature-not-verified); set alg none with empty signature; brute-force a weak HS256 secret then re-sign; inject jwk (self public key), jku (hosted key set URL), kid (key selection) to control the verification key; RS256->HS256 confusion using the public key as HMAC secret.
- Bypasses used: none-filter obfuscation; jku allowlist bypass; kid manipulation.
- Impact: Auth bypass, privesc, impersonation.
- Bounty: n/a (reference).
- One-line lesson: Ban none, pin an explicit algorithm allowlist, verify signatures robustly, and treat every header key-selector as untrusted.
- Prevention: ban none / explicitly authorise the right algorithm; strong per-environment secrets; no dynamic key fetching from token headers; set exp; store tokens safely.
- Source: Vaadata, JWT: Vulnerabilities, Common Attacks and Security Best Practices. https://www.vaadata.com/en/blog/jwt-json-web-token-vulnerabilities-common-attacks-and-security-best-practices/
