# Critical vulnerabilities in JSON Web Token libraries

Source URL: https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/
Author: Tim McLean (guest post, Auth0), 2015-03-31 (foundational paper)
Scraped: 2026-12-24

---

The foundational disclosure that named the two JWT verification flaws that still recur: the "none" algorithm and RSA-vs-HMAC (algorithm) confusion. Originally affected node-jsonwebtoken, pyjwt, namshi/jose, firebase/php-jwt, kjur/jsjws when used with asymmetric keys.

## JWT structure

A JWT has three parts: header, payload, signature.
- Header names the signing algorithm, e.g. {"alg":"HS256","typ":"JWT"}. HS256 means HMAC-SHA256.
- Payload holds the claims, e.g. {"loggedInAs":"admin","iat":1422779638}. iat is "issued at".
- Signature: base64url the header and payload, join with a period, then signature = HMAC-SHA256(key, unsignedToken). The final token is base64url(header).base64url(payload).base64url(signature).

The whole model rests on the server verifying the signature with its key, so the claims are trustworthy.

## The core problem

To verify a token you must first know which algorithm signed it, and that comes from the alg field in the header. But the header has not been validated yet, so to validate the token you must let the attacker choose the verification method. This has disastrous implications.

## The "none" algorithm

The spec defines a none algorithm, meant for situations where token integrity was already verified elsewhere. It is one of only two mandatory-to-implement algorithms (the other is HS256). Some libraries treated a none-signed token as a valid token with a verified signature, so anyone could craft their own signed tokens with any payload and get arbitrary account access.

Building such a token: change the header alg to none, make any payload change, use an empty signature (signature = ""). Most implementations now reject none when a secret key was provided, but that does not fix the underlying issue: attackers still control the algorithm choice.

## RSA or HMAC (algorithm confusion)

Asymmetric algorithms (RSA, ECDSA) sign with a private key and verify with the public key. Most JWT libraries expose verify(token, verificationKey). For HMAC the verificationKey is the server's secret signing key; for an asymmetric algorithm it is the public key.

An attacker abuses this: if the server expects an RSA-signed token but receives an HMAC-signed token, it treats the public key as an HMAC secret key. HMAC secret keys are meant to be private, but public keys are public. So an attacker with the public key can forge a token the server accepts:

    forgedToken = sign(tokenPayload, 'HS256', serverRSAPublicKey)

The trickiest part is making serverRSAPublicKey byte-identical to the server's verification key: same format and no extra or missing line breaks. Result: anyone who knows the public key can forge accepted tokens.

## Recommendations

JWT libraries should add an algorithm parameter to the verify function: verify(token, algorithm, verificationKey). The server already knows which algorithm it signs with, and it is not safe to let the attacker supply that value. When multiple algorithms must be supported, use a separate key per algorithm, keyed by the kid (key ID) field, so the server (not the attacker) controls how a key is used. Libraries arguably should not even look at the alg header except to check it matches the expected algorithm.

Anyone using a JWT implementation must ensure tokens with a different signature type are rejected. Use any algorithm allowlist/blocklist mechanism the library offers, and audit security-critical open-source libraries.

The author proposed deprecating the header alg field entirely, since key IDs provide an adequate alternative and dependence on alg keeps producing security flaws.

Context: JWTs underpin OpenID Connect ID tokens (on top of OAuth2), and the industry also widely uses JWTs as OAuth2 access tokens.
