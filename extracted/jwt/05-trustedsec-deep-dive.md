# Extraction: TrustedSec - Keys to JWT Assessments (cheat sheet to deep dive)

- Vuln type / sub-variant: Practitioner assessment workflow. Signature validation (not validated / excluded), weak HMAC secret, key confusion, jwk injection, jku + x5u injection, kid attacks. Framed as an assessment cheat sheet then a deep dive.
- Target type: JWT-based session management; identifying the session mechanism first, then JWT-specific testing.
- Recon signal: Information gathering - where is the token, which alg, is there a jwks endpoint, which library/stack. "Required" vs optional checks.
- Root cause: Verification gaps and attacker-controlled key selection, as elsewhere.
- Exploitation steps (deep dive per section):
  - Signature validation: tamper claims, resend; confirm whether the signature is actually checked.
  - Weak HMAC secret: offline crack (hashcat/jwt_tool), then re-sign.
  - Signature exclusion: none / empty signature, with filter-bypass variants.
  - Key confusion: RS256->HS256 using the exposed public key as HMAC secret (serialization matters).
  - Injecting jwk: embed your own public key in the header, sign with the matching private key.
  - Injecting jku and x5u: host your key set / cert chain and point the header at it; watch for the fetch (also an SSRF oracle).
  - kid attacks: path traversal to a known/empty file, and injection (SQL/command) via kid.
- Bypasses used: none-filter obfuscation; jku/x5u host filtering bypass; kid traversal/injection; key serialization variants for confusion.
- Impact: Token forgery -> auth bypass, privesc, ATO.
- Bounty: n/a (reference).
- One-line lesson: Work a repeatable checklist: identify -> gather info -> test signature validation -> weak secret -> exclusion -> confusion -> jwk/jku/x5u/kid, in order.
- Prevention: strict algorithm + key allowlist; no header-driven key fetching; validate kid; strong secrets.
- Source: TrustedSec, Keys to JWT Assessments - From a Cheat Sheet to a Deep Dive. https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive
