---
name: jwt
description: Use when an application authenticates, manages sessions, or makes access-control decisions with a JSON Web Token (a base64url header.payload.signature string in a cookie, an Authorization Bearer header, a request body, or a URL), and you want to forge or tamper a token the server will accept. Covers flawed signature verification (decode instead of verify; alg=none and its case/type/array/stripping variants), weak HMAC secret brute-force (hashcat -m 16500), RS256-to-HS256 algorithm/key confusion (with an exposed JWKS or by deriving the key from two tokens), JOSE header-parameter injection (self-signed jwk, jku/x5u JWKS spoofing with SSRF-style host-allowlist bypass, x5c cert injection, kid path traversal to /dev/null, kid SQL and OS-command injection), ECDSA crypto bugs (ES256 same-nonce private-key recovery, the all-zero r=s=0 psychic signature CVE-2022-21449), JWE-wrapped plaintext bypass, the cty header as an XXE/deserialization pivot, and abusing claims themselves (forged-claim privilege escalation and IDOR, missing exp/replay, and cross-service or cross-tenant replay when aud/iss are not pinned). Research/methodology only: it does not send requests to live targets.
---

# JWT attacks

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's JWT topic, its
algorithm-confusion section, and the eight-lab ladder; Tim McLean's foundational Auth0 disclosure of the
none and RSA/HMAC-confusion flaws; TrustedSec's assessment deep dive; AppSec Labs' test-and-fix guide;
Vaadata; the Jsmon algorithm-confusion/jku/kid-SQLi-to-ATO writeup with its 2025 CVE table; HackTricks'
full catalogue; BreachLine's attack-chains research; and Alvin Ferdiansyah's real alg=none directory
enumeration). Every pattern traces to `sources.md`.

**The one idea:** a JWT is a self-contained claim ("I am carlos", "isAdmin: true") that the server trusts
because it is **signed**. The server stores nothing: the token is the only evidence. So the entire
security of the mechanism is the **signature check**, and that check is performed using parameters the
**attacker supplies in the unverified header** (`alg` chooses the algorithm; `jwk`/`jku`/`x5u`/`x5c`/`kid`
choose the key). Every JWT attack is one of two moves:
- **Forge a token the server accepts** by defeating the signature check: make it verify nothing (none /
  decode-not-verify), verify with a secret you know (weak HMAC, kid->known file, kid SQLi), or verify with
  a key you chose (jwk/jku/x5c injection, RS256->HS256 confusion, ECDSA math bugs).
- **Abuse a valid token's claims**: the claims ARE the authorization, so a forged (or replayed) token
  lets you change identity/role, enumerate objects, or cross a trust boundary (aud/iss not pinned).

**Exploit = get the server to accept a token whose claims you control -> then the claims drive the
impact (privilege escalation, impersonation, IDOR/enumeration, account takeover).** The forge is only
half the bug; what the claims let you do is the other half.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Forging an
accepted token is an authentication bypass against real infrastructure, so prove any of this only on a
sanctioned lab (PortSwigger) or a target you are authorized to test, and keep OAST/jku callbacks and any
kid SQLi/OS-command payloads non-destructive and in scope. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "make the server accept a token I control, then abuse the claims". The
downstream sinks it pivots into belong to sibling skills: `kid` SQL injection is `sqli`, `kid` OS-command
injection is `os-command-injection`, the `cty` header into `text/xml`/serialized-object is `xxe` /
`insecure-deserialization`, and a `jku`/`x5u` fetch you point at internal infrastructure is `ssrf`. The
forged-claim identity/object abuse overlaps `access-control` and `idor`; OAuth/OIDC-specific token
handling (id_token, request_uri/JKU in an OIDC flow) is the `oauth` skill. Here those are the payoff of a
JWT the server was tricked into trusting.

## 1. Recognize it

A JWT is three base64url segments joined by dots: `header.payload.signature`. The header and payload are
just base64url JSON (decode them with jwt.io, `jwt_tool`, or Burp's JWT Editor); the signature is binary.
Tells and first moves:
- **Find the token**: a cookie (often `session`), an `Authorization: Bearer` header, a request body
  field, or a URL parameter. Decode header and payload.
- **Read the header**: `alg` (HS256 symmetric vs RS256/ES256 asymmetric), and any of `kid`, `jwk`, `jku`,
  `x5u`, `x5c`, `cty`, `typ`. Each key-selector is an attack surface.
- **Read the payload**: `sub`/`username`, `role`/`isAdmin`/`rights`, object ids, `iss`, `aud`, `exp`,
  `iat`, `jti`. These are what you will tamper and what drives impact.
- **The decisive question**: *is the signature actually checked?* Tamper one claim, resend, and watch for
  200 (accepted) vs 401/500 (rejected). A verbose validation error ("Error during validation: ...") is a
  gift: it is an oracle telling you which token shapes get further.
- **Enumerate key material**: `/.well-known/jwks.json`, `/jwks.json`, `/oauth2/jwks`,
  `/.well-known/openid-configuration` (-> `jwks_uri`). An exposed public key enables algorithm confusion.
- Burp Scanner (2022.5.1+) auto-detects several JWT issues; `jwt_tool` and the JWT Editor extension drive
  the manual attacks.

## 2. Where it hides

Anywhere JWTs carry trust: login/session cookies, API bearer tokens, password-reset and email-verify
tokens, SSO/OIDC id_tokens and access_tokens, and especially **microservice meshes and multi-tenant
systems** where many verifiers trust a shared issuer key. The highest-value spots: asymmetric (RS256)
apps that also expose their public key (confusion); apps that resolve `jku`/`kid` dynamically; custom
auth middleware and gateways where verification is inconsistent across services (one service verifies,
another only decodes); and tokens whose payload is itself the authorization context (forge the token and
you forge identity + what you can see).

## 3. Test methodology

1. **Decode and map.** Identify the token, decode header+payload, note `alg`, every key-selector header,
   and every security-relevant claim.
2. **Is it verified at all?** Change a claim (e.g. `sub` -> `administrator`, `isAdmin` -> true) and
   resend with the SAME signature. Accepted -> the server uses `decode()` not `verify()`; you are done.
3. **Strip the signature.** Set `alg` to `none` with an empty signature (keep the trailing dot). If a
   naive filter blocks the string `none`, try `None`/`NONE`/`nOnE`/` none`/`none `/`["none"]`, and test
   both an empty third segment (`header.payload.`) and a missing one (`header.payload`).
4. **Attack the secret (HS256).** Grab a valid token and run `hashcat -a 0 -m 16500 <jwt> <wordlist>`
   (wallarm `jwt.secrets.list`) offline; also try app names and framework defaults. Recover -> re-sign any
   claims. Look for leaked/example/vendor-default keys in repos and deployment artifacts.
5. **Attack the key selection (asymmetric / header injection).**
   - `jwk`: embed your own public key in the header, sign with your private key (JWT Editor -> Attack ->
     Embedded JWK).
   - `jku`/`x5u`: host your JWK Set / cert and point the header at it; watch your server log for the fetch
     (also an SSRF oracle). Beat host allowlists with `allowed.com.evil.com`, `allowed.com@evil.com`, an
     open redirect/SSRF on the trusted host, or HPP.
   - `kid`: path-traverse to a predictable empty file (`../../../../dev/null`) and sign with an empty
     secret; or inject SQL (`x' UNION SELECT 'known'-- `) / OS commands into the key lookup.
   - `x5c`: inject a self-signed certificate.
6. **Algorithm confusion (RS256 -> HS256).** If the app verifies RS256 with a public key you can get
   (jwks endpoint, or derive from two tokens with `sig2n`/`rsa_sign2n`), set `alg` to HS256 and sign with
   that public key as the HMAC secret. Byte-match the key format (X.509 PEM vs PKCS1, DER, trailing
   newline or not); experiment.
7. **Abuse the claims.** Whatever forge worked, change `role`/`isAdmin`/`sub`/object-ids to escalate or
   enumerate; test `exp` removal/replay; and (meshes) replay a valid low-priv token against another
   service/tenant whose verifier does not pin `aud`/`iss`.
8. **Prove impact** by performing a privileged action or reading another user's data with the forged
   token, not just by getting a 200.

## 4. Known techniques (summary)

**Forge by defeating verification:** decode-not-verify (tamper, same sig); `alg=none` (+ case/type/array
/stripping variants); weak HMAC secret (hashcat `-m 16500`, jwt_tool); `kid` -> `/dev/null` empty secret;
`kid` SQLi returning a known key. Detail in `references/signature-bypass-and-weak-secrets.md`.

**Forge by choosing the key (header injection + confusion):** self-signed `jwk`; `jku`/`x5u` JWKS
spoofing (+ host-allowlist bypass + SSRF oracle); `x5c` cert injection; RS256->HS256 confusion (exposed or
derived key); ES256 same-nonce private-key recovery; ES256/384/512 all-zero `r=s=0` psychic signatures
(CVE-2022-21449); JWE-wrapped PlainJWT bypass. Detail in `references/header-injection-jwk-jku-kid.md` and
`references/algorithm-confusion-and-crypto.md`.

**Abuse the claims:** forged-claim privilege escalation and IDOR/enumeration (claims-as-authz); missing
`exp` / replay / missing `jti`; cross-service and cross-tenant replay when `aud`/`iss` are unpinned; `cty`
header pivot to XXE/deserialization once the signature is bypassed. Detail in
`references/claims-replay-and-reporting.md`.

**Impact:** authentication bypass, privilege escalation, impersonation, IDOR/mass enumeration, lateral
movement across services/tenants, account takeover; SSRF (jku/x5u) and RCE pivots (kid OS-injection, cty
deserialization) as escalations.

## 5. Common false positives

- **The token is re-verified and rejected.** A decoded token looks editable, but the server actually
  calls `verify()` and returns 401/500 on your tamper. Confirm the server ACCEPTS the modified token
  (privileged action succeeds) before reporting; a changed-but-rejected token is not a finding.
- **`none` blocked but you still got 200 for another reason.** Run negative controls (malformed token,
  wrong-alg real signature, tampered HS256) as Alvin did; only report none if ONLY the none token is
  accepted, ruling out a generic validation failure that returns data by accident.
- **A jku/x5u callback with no acceptance.** Your server logged the fetch (proves SSRF-style retrieval,
  worth noting) but the forged token was still rejected. That is an SSRF lead, not a signature bypass.
- **Weak-secret "crack" that is actually a test fixture.** Lab/demo secrets prove the technique but are
  not a real finding on production; confirm the recovered secret signs a token production accepts.
- **Expired-token acceptance on an endpoint that does not matter.** Missing `exp` enforcement is only
  impactful where replay grants access; show the replay works on a sensitive action.
- **Claims change but authorization is enforced server-side.** You flipped `isAdmin` but a separate
  server-side check still gates the action. No privesc; it is just a cosmetic claim.

## 6. Reporting

Lead with the **forge** (which verification flaw: unverified/none/weak-secret/header-injection/confusion,
with the exact token you sent) and the **impact** (the privileged action or other user's data you reached
with it). Show the original token, the modified token, the request, and the response proving acceptance,
plus negative controls that rule out a coincidental 200. For a secret crack, give the recovered secret and
a freshly minted token. For jku/x5u, include the callback log and note the SSRF surface. For
cross-service/tenant replay, show the same token accepted by a verifier it was never minted for. State the
severity in terms of auth bypass / ATO / mass enumeration, not "JWT misconfiguration". Give the fix:
up-to-date library; verify with an explicit algorithm + key allowlist (never let the token's `alg` pick
the method; reject `none`); strong per-environment CSPRNG secrets; no dynamic key fetching from
`jwk`/`jku`/`x5u` (allowlist if unavoidable); validate/parameterize `kid`; enforce `exp`, `aud`, `iss`,
`jti`; and base authorization on a server-established identity, not on caller-supplied claims alone. Detail
in `references/claims-replay-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (10 sources, 10 extracted notes) with links.
