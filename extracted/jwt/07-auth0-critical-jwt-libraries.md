# Extraction: Auth0 / Tim McLean - Critical vulnerabilities in JWT libraries (2015, foundational)

- Vuln type / sub-variant: The original disclosure of the two recurring verification flaws: the none algorithm and RSA-vs-HMAC (algorithm) confusion.
- Target type: JWT libraries across languages (node-jsonwebtoken, pyjwt, namshi/jose, firebase/php-jwt, kjur/jsjws) used with asymmetric keys.
- Recon signal: A verify(token, key) API that derives the algorithm from the token header; an asymmetric app passing a fixed public key.
- Root cause: To verify you must know the algorithm, which comes from the unvalidated header, so the attacker chooses the verification method. none was treated as "verified"; and an HMAC-signed token verified with the public key makes the library use the public key as an HMAC secret.
- Exploitation steps: none - set alg none, empty signature, arbitrary payload. Confusion - forgedToken = sign(payload, 'HS256', serverRSAPublicKey); make serverRSAPublicKey byte-identical to the server's verification key (exact format, no extra/missing newlines).
- Bypasses used: n/a (root-cause disclosure).
- Impact: Verification bypass -> arbitrary account access/impersonation.
- Bounty: n/a (Auth0 Security Researcher Hall of Fame guest post).
- One-line lesson: Libraries should never let the token's alg select the verification method; pass an explicit algorithm to verify() and reject none. This is the root cause behind nearly every later JWT CVE.
- Prevention: verify(token, algorithm, key) with an explicit algorithm; separate key per algorithm keyed by kid; audit crypto libraries. Author proposed deprecating the alg header.
- Source: Auth0 blog, Tim McLean, Critical vulnerabilities in JSON Web Token libraries (2015-03-31). https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/
