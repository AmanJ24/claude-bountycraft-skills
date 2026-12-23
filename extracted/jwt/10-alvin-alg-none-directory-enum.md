# Extraction: Alvin Ferdiansyah - alg=none auth bypass to partner-directory enumeration (REAL)

- Vuln type / sub-variant: alg=none signature bypass chained with claims-as-authorization (the token itself carries the authz context, so forging it also forges identity -> IDOR-style enumeration).
- Target type: A partner portal API; every request carried a Bearer JWT whose payload held the entire authorization context (caller id, rights array, allowed partner ids).
- Recon signal: 500 "Error during validation: " with no token = the server describes its own validation failures (a feedback oracle for which token shapes are accepted). Token payload contains a user object with id + rights + partners list.
- Root cause: The signature was never verified, and the authorization check compared two values both controlled by the requester (query-string id vs the id in the forged token), with no trusted identity source.
- Exploitation steps:
  1. Build a none token by hand: header {"alg":"none","typ":"JWT"}, payload with the user object; base64url each (strip = padding); join with dots leaving an empty third segment (keep the trailing dot).
  2. Send to GET /api/partner?id=11 -> HTTP 200 with the full record. No account, cookie, session, or key.
  3. Negative controls proved specificity: no token 500, malformed rejected, RS256 real-sig rejected, HS256 tampered 500, alg=none 200.
  4. Enumerate: loop pid 1..N, mint a none_token(pid) and request ?id=pid; many returned real records (account numbers, billing, addresses, phone/fax, emails). No effective rate limit.
- Bypasses used: alg=none; base64url padding strip; trailing dot (missing it makes parsers reject before reading alg).
- Impact: Unauthenticated auth bypass + full partner-directory PII enumeration (real businesses).
- Bounty: Not stated (filed as a confirmed report; a partner portal engagement).
- One-line lesson: alg=none still works, and when the token also carries the authorization data, one forged unsigned token becomes arbitrary identity + object enumeration; always chain the signature bypass into what the claims control. Use the server's verbose validation errors as an oracle.
- Checklist from the post (other forge techniques): alg case/type/array variants, signature stripping (empty vs missing 3rd segment), RS256->HS256, weak HS256 (hashcat -m 16500), jwk injection, jku/x5u/x5c, kid traversal (/dev/null), kid SQL/command injection, cross-environment/vendor-default key reuse.
- Prevention: validate signature + required claims before trusting anything; reject none unconditionally; algorithm+key allowlist; never trust kid/jwk/jku/x5u/x5c without strict validation; base authorization on a server-established identity, not two caller-supplied values; keep object-level authz even after fixing the signature.
- Source: Alvin Ferdiansyah, Revisiting JWT Token Forgery Attack on a Recent Bounty Target (InfoSec Write-ups). https://infosecwriteups.com/revisiting-jwt-token-forgery-attack-on-a-recent-bounty-target-bfe4a423f3df
