# Recognizing JWTs and mapping the attack surface

## Spotting a JWT
Three base64url segments joined by dots: `header.payload.signature`. The first two decode to JSON; the
third is a binary signature (empty for `alg=none`). base64url, not standard base64: `+`->`-`, `/`->`_`,
no `=` padding. Common locations: a cookie (frequently named `session`), `Authorization: Bearer <jwt>`, a
JSON body field, or (worse practice) a URL parameter.

Decode with jwt.io, `jwt_tool <token>`, Burp's JWT Editor (adds a JSON Web Token message-editor tab), or
`echo <segment> | base64 -d` (add padding). Burp Suite Pro 2022.5.1+ Scanner flags several JWT issues
automatically.

## Header fields that matter
- `alg`: HS256/384/512 (symmetric HMAC) vs RS256/384/512, ES256/384/512, PS256 (asymmetric). Also the
  literal `none`.
- `kid` (Key ID): selects which key to verify with; may index a DB row or a file path.
- `jwk`: an embedded public key (JSON Web Key) inside the header.
- `jku` / `x5u`: a URL the server fetches to get the key set / cert chain.
- `x5c`: an embedded X.509 certificate chain.
- `cty`: content type of the payload; parsing libraries may honour `text/xml` or
  `application/x-java-serialized-object`.
- `typ`: usually `JWT`.

## Payload claims that matter
Registered: `iss` (issuer), `sub` (subject/identity), `aud` (audience/intended recipient), `exp`
(expiry), `nbf` (not before), `iat` (issued at), `jti` (unique id, for replay defence). Custom:
`role`/`isAdmin`/`rights`/`scope` (authorization), and object ids. These are what you tamper and what
produces impact.

## The decisive triage step
Change exactly one claim and resend, keeping everything else identical:
- Accepted (privileged action works / 200 with changed identity) -> signature not verified (decode-not-
  verify). Done.
- Rejected (401/500) -> the signature is checked; move to secret/key attacks.
Watch error messages. A verbose "Error during validation: ..." is an oracle: feed it malformed and
differently-signed tokens and record which shapes advance (Alvin used exactly this).

## Enumerate key material first
Public keys / JWK Sets are often at `/.well-known/jwks.json`, `/jwks.json`, `/oauth2/jwks`, or named in
`/.well-known/openid-configuration` under `jwks_uri`. An exposed RSA public key is the precondition for
the RS256->HS256 confusion attack; if none is exposed, you can still derive it from two tokens
(`portswigger/sig2n`, `silentsignal/rsa_sign2n`). Also hunt for leaked/example/vendor-default secrets in
public repos and deployment artifacts, and compare jwks moduli across dev/staging/prod (shared key pair =
cross-environment forging).

## Tooling
- `jwt_tool`: `-X a` algorithm confusion, `-X s` JWKS spoof, `-C -d <wordlist>` crack, `-I -pc <claim>
  -pv <value>` inject, `-X i` embedded jwk.
- Burp JWT Editor: Keys tab (RSA/symmetric key gen + JWK/PEM conversion), JSON Web Token tab, Attack menu
  (Embedded JWK, etc.).
- hashcat `-m 16500` for HS secrets. `sig2n`/`rsa_sign2n` for key derivation.

## The two-move model
Everything below is either (a) forge a token the server accepts (defeat the signature check) or (b) abuse
the claims of a token it already trusts. Keep both in mind: the forge is worthless without a claim that
grants something, and a valid token can be dangerous via replay even with no forge at all.
