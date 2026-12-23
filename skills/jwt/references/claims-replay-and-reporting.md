# Abusing claims, replay across boundaries, and reporting

A forged token is only as valuable as what its claims let you do, and a VALID token can be dangerous when
reused where it should not be accepted. This file covers the "second half" of a JWT bug and how to write
it up.

## Claims are the authorization
In stateless JWT auth the payload IS the authorization context, there is no server session to consult. So
once you can forge (or the server never verifies), the claims drive everything:
- **Privilege escalation**: flip `role`/`isAdmin`/`rights`/`scope`/`groups`.
- **Impersonation**: change `sub`/`username`/`uid` to another user.
- **IDOR / mass enumeration**: if the token carries which object ids the caller may see (as in Alvin's
  partner portal), forge one token per id and loop. The endpoint's "authorization check" that compares a
  query id to the token id is meaningless when both are attacker-controlled. Cross-reference `idor` and
  `access-control` for the object-level impact.

Prove impact by performing the privileged action, not by decoding a nice-looking forged token.

## Lifetime and replay
- **Missing/ignored `exp`**: capture a token and replay it long after it should have expired. Impact
  where a stolen/old token still grants access.
- **Missing `jti`** (or `jti` not tracked): the same token can be replayed indefinitely; relevant for
  one-time tokens (password reset, email verify).
- **`nbf`/`iat` not enforced**: pre-dated or future tokens accepted.

## Cross-service and cross-tenant replay (unpinned aud/iss)
In a microservice mesh or multi-tenant platform, many verifiers often trust one shared issuer key. A
token legitimately minted for service A (or tenant 1) is accepted by service B (or tenant 2) when the
verifier does NOT pin:
- `aud` to its own service identity, or
- `iss` to the expected issuer/tenant.
Replay a real low-privilege token verbatim against the other service/tenant; if accepted, that is lateral
movement with a fully valid signature and no forge at all. This is why "the signature is valid" is not
sufficient.

## The cty / downstream pivots (recap)
Once the signature is bypassed, `cty: text/xml` or `application/x-java-serialized-object` can route the
payload into an XML/deserialization parser (`xxe`, `insecure-deserialization`); `kid` SQL/OS injection
reaches `sqli`/`os-command-injection`; `jku`/`x5u` fetches reach `ssrf`. Report the JWT flaw as the entry
and the pivot as the escalation.

## Reporting checklist
1. **Forge / flaw**: name it precisely (unverified signature / alg=none / weak HS secret / jwk / jku /
   x5c / kid traversal / kid SQLi / RS256->HS256 confusion / psychic signature / unpinned aud replay).
2. **Evidence**: original token, modified/forged token (decoded header+payload), the exact request, and
   the response proving acceptance. Include negative controls (malformed, wrong-alg real sig, tampered
   sig) so a coincidental 200 is ruled out.
3. **Impact**: the privileged action performed, the other user's data read, the object enumeration, or
   the service/tenant boundary crossed, stated as auth bypass / privilege escalation / ATO / mass data
   exposure (with CVSS-style severity), not "JWT misconfiguration".
4. **For a secret crack**: the recovered secret and a freshly signed token production accepts.
5. **For jku/x5u**: your server's fetch log (and note the SSRF surface).
6. **Scope note**: forging an accepted token is an authentication bypass against real infrastructure;
   state you tested only on an authorized target and kept OAST/injection payloads non-destructive.

## Fixes to recommend
- Use an up-to-date, well-understood JWT library.
- Verify with an EXPLICIT algorithm allowlist and a key bound server-side; never let the token's `alg`
  choose the method; reject `none` unconditionally.
- Strong, per-environment secrets from a CSPRNG (>=32 bytes for HS256), kept in a secret store.
- Do not fetch keys from `jwk`/`jku`/`x5u`/`x5c` in the token; use a pre-registered JWK Set; if a remote
  JWKS is unavoidable, allowlist the exact host.
- Validate/parameterize `kid` (allowlist or UUID format; parameterized query; never a filesystem path).
- Enforce `exp` (short lifetimes), `aud` (pin to this service), `iss` (pin per tenant/issuer), and track
  `jti` for one-time tokens; support server-side revocation.
- Base authorization on a server-established identity and object-level checks, not on claims alone.
- Keep libraries patched against the ECDSA floor (CVE-2022-21449) and JWE-wrapping bypasses.
