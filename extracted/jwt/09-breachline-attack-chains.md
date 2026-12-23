# Extraction: BreachLine - JWT Attack Chains (algorithm confusion, JWKS poisoning, cross-service replay)

- Vuln type / sub-variant: Five chains against real key-loading code: (1) algorithm confusion vs a verifier that accepts both RS256 and HS256 and loads the same RSA public key; (2) JWKS resolution poisoning via jku/x5u/jwk; (3) kid as an injection sink (file path / SQL); (4) cross-service and cross-tenant replay (aud/iss not pinned); (5) the crypto floor (CVE-2022-21449 psychic signatures).
- Target type: Microservice meshes / multi-tenant systems with a shared issuer key and per-service verifiers; apps with dynamic key loading.
- Recon signal: A verifier whose key is a fixed RSA public key but whose alg comes from the token; a jku that is fetched; a kid used in open(kid).read() or a SQL lookup; a token with aud=serviceA replayed to serviceB.
- Root cause: The verifier trusts token-supplied algorithm/key hints, or trusts a shared upstream key without pinning aud/iss per service/tenant.
- Exploitation steps:
  - Confusion: sign role=admin with HS256 using the published RSA public key; if the first encoding fails retry with DER bytes or PEM without the trailing newline.
  - JWKS poisoning: host https://attacker.example/jwks.json with your key under a chosen kid; set jku to it; dangerous variant sets jku to an SSRF/open-redirect on a trusted host to pass a naive "must be on our domain" check while serving attacker content.
  - kid injection: point kid at a known-empty file and sign with the empty key; or kid "x' UNION SELECT 'known_secret'-- " to make the lookup return a chosen value.
  - Cross-service/tenant replay: replay a real low-priv token verbatim against another service/tenant that trusts the shared issuer key and does not pin aud/iss.
- Bypasses used: key-encoding retries (DER/PEM-no-newline); jku allowlist bypass via SSRF/open-redirect on a trusted host.
- Impact: Forged admin tokens; lateral movement across services/tenants; auth bypass via the ECDSA crypto floor.
- Bounty: n/a (research).
- One-line lesson: Think in chains - confusion and JWKS poisoning forge a token, but cross-service/cross-tenant replay abuses a VALID token where aud/iss is not pinned; the fix set is: pin algorithm, pin key source, pin aud and iss per verifier.
- Prevention: verification architecture that pins algorithm + key + aud + iss; no dynamic jku fetching; validate kid; patch the ECDSA floor.
- Source: BreachLine, JWT Attack Chains: Algorithm Confusion and JWKS Poisoning. https://breachline.io/research/jwt-attack-chains
