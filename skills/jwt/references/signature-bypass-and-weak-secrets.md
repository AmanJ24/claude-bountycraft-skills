# Signature-verification bypasses and weak secrets

These forge a token without any key the attacker should not have.

## 1. Decode instead of verify (unverified signature)
Libraries expose two methods: one verifies the signature, one only decodes (Node `jsonwebtoken`:
`verify()` vs `decode()`; PyJWT: `decode(..., verify=False)`). A dev who calls the decode-only path never
checks the signature. Test: change a claim (`sub`->`administrator`, `isAdmin`->true), keep the original
signature, resend. If accepted, you own the claims. This is PortSwigger's APPRENTICE "authentication
bypass via unverified signature" lab.

## 2. alg=none (unsecured JWT)
The spec defines `alg: none` for tokens already verified by other means, with an empty signature. Some
servers treat it as "verified". Build it: header `{"alg":"none","typ":"JWT"}`, your payload, and an empty
third segment, keeping the trailing dot (`base64url(header).base64url(payload).`). Strip `=` padding.
Dropping the trailing dot makes many parsers reject the token as malformed before they read `alg`.

Filter-bypass variants when the server blocks the exact lowercase string `none`:
- case: `None`, `NONE`, `nOnE`
- whitespace: `" none"`, `"none "`
- type confusion: `"alg":["none"]`
- unexpected encoding of the header

Signature stripping (keep the real alg, remove the signature): test BOTH shapes, because parsers treat
them differently:
- `eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiIxMSJ9.`  (explicitly empty third segment)
- `eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiIxMSJ9`   (missing third segment)

Discipline (from Alvin's real finding): run negative controls so a coincidental 200 is not mistaken for a
none bypass:
```
no token                 -> 500 validation error
malformed token          -> rejected
RS256 real signature     -> rejected
HS256 tampered signature -> 500 / no data
alg=none empty signature -> 200 full data   <- only this accepted = genuine none bypass
```

## 3. Weak HMAC secret (HS256/384/512)
Symmetric algorithms sign and verify with one secret. If it is guessable, you re-sign arbitrary claims.
Crack offline (no requests to the server):
```
hashcat -a 0 -m 16500 <jwt> <wordlist>        # mode 16500 = JWT
# wordlist: https://github.com/wallarm/jwt-secrets/blob/master/jwt.secrets.list , rockyou, etc.
# output: <jwt>:<secret>    (re-run with --show)
```
Also try app names, the framework's documented default/example secret, and copy-pasted tutorial secrets.
hashcat tries each candidate as the HMAC key and compares to the real signature, so a huge wordlist is
still fast. Very short secrets can be brute-forced character-by-character. With the secret, re-sign any
header+payload (JWT Editor: add the symmetric key, Sign; or `jwt.encode(payload, secret, "HS256")`).
This is PortSwigger's PRACTITIONER "weak signing key" lab.

Related: published example signing keys left in deployment; deriving the secret from leaked config + DB
data; vendor-default keys discoverable by matching a jwks modulus against a public package/repo.

## 4. kid -> known/empty key (bridges to algorithm confusion)
If the server supports a symmetric algorithm and uses `kid` to load the HMAC key from a file, point `kid`
at a predictable empty file so the "secret" is the empty string, then sign with an empty key:
```
{"alg":"HS256","kid":"../../../../../dev/null"}   # reads "" -> HMAC key is ""
```
(`/dev/null` exists on most Linux hosts.) PortSwigger's "kid header path traversal" lab. The SQLi/OS
variants of `kid` are in `header-injection-jwk-jku-kid.md`.

## Confirming
A forged token is a finding only when the server ACCEPTS it for a privileged action. Always demonstrate
the action (read another user's data, hit an admin route), not just a 200.
