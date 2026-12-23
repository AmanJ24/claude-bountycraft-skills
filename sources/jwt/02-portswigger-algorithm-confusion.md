# Algorithm confusion attacks | PortSwigger Web Security Academy

Source URL: https://portswigger.net/web-security/jwt/algorithm-confusion
Scraped: 2026-12-24

---

Algorithm confusion attacks (also known as key confusion attacks) occur when an attacker can force the server to verify a JWT signature using a different algorithm than the developers intended. If not handled properly, attackers can forge valid JWTs containing arbitrary values without knowing the server's secret signing key.

## Symmetric vs asymmetric algorithms

JWTs can be signed with different algorithms. Some, such as HS256 (HMAC + SHA-256), use a symmetric key: the server uses a single key to both sign and verify. This must be kept secret like a password.

Other algorithms, such as RS256 (RSA + SHA-256), use an asymmetric key pair: a private key the server uses to sign, and a mathematically related public key used to verify. The private key must stay secret, but the public key is often shared so anyone can verify tokens the server issued.

## How algorithm confusion vulnerabilities arise

They typically arise from flawed JWT library implementation. Although verification differs per algorithm, many libraries provide a single algorithm-agnostic verify() method that relies on the alg parameter in the token header to decide how to verify.

Simplified pseudo-code of a generic verify() method:

    function verify(token, secretOrPublicKey){
        algorithm = token.getAlgHeader();
        if(algorithm == "RS256"){ // Use provided key as an RSA public key }
        else if (algorithm == "HS256"){ // Use provided key as an HMAC secret key }
    }

Problems arise when developers who use this method assume it will only handle asymmetric tokens like RS256, so they always pass a fixed public key:

    publicKey = <public-key-of-server>;
    token = request.getCookie("session");
    verify(token, publicKey);

If the server receives a token signed with a symmetric algorithm like HS256, the generic verify() treats the public key as an HMAC secret. So an attacker can sign the token using HS256 and the public key, and the server verifies with the same public key.

Note: the public key used to sign must be absolutely identical to the public key stored on the server, including format (such as X.509 PEM) and non-printing characters like newlines. You may need to experiment with formatting for the attack to work.

## Performing an algorithm confusion attack

High-level steps:
1. Obtain the server's public key.
2. Convert the public key to a suitable format.
3. Create a malicious JWT with a modified payload and the alg header set to HS256.
4. Sign the token with HS256, using the public key as the secret.

### Step 1 - Obtain the server's public key

Servers sometimes expose public keys as JSON Web Key (JWK) objects via a standard endpoint such as /jwks.json or /.well-known/jwks.json. They may be stored in a keys array (a JWK Set). Example JWK Set with kty RSA, e AQAB, kid, and n fields. Even if the key is not exposed, you may be able to extract it from a pair of existing JWTs.

### Step 2 - Convert the public key to a suitable format

When verifying, the server uses its own copy of the key (local filesystem or database), which may be in a different format. For the attack, the key you sign with must be byte-identical to the server's local copy, same format, every byte matching including non-printing characters. Example assumes X.509 PEM. The JWT Editor Burp extension can convert a JWK to PEM:
1. In JWT Editor Keys tab, click New RSA Key, paste the JWK.
2. Select PEM and copy the resulting PEM key.
3. In Decoder, Base64-encode the PEM.
4. Back in JWT Editor Keys, click New Symmetric Key.
5. Click Generate to make a new key in JWK format.
6. Replace the generated k parameter value with the Base64-encoded PEM key.
7. Save the key.

### Step 3 - Modify your JWT

Once the public key is in a suitable format, modify the JWT as you like. Make sure the alg header is set to HS256.

### Step 4 - Sign the JWT using the public key

Sign the token using HS256 with the RSA public key as the secret.

LAB (EXPERT): JWT authentication bypass via algorithm confusion.

## Deriving public keys from existing tokens

When the public key is not readily available, you may still test for algorithm confusion by deriving the key from a pair of existing JWTs. This is relatively simple using tools such as jwt_forgery.py from the rsa_sign2n GitHub repository (silentsignal/rsa_sign2n). PortSwigger also provides a simplified version run as one command:

    docker run --rm -it portswigger/sig2n <token1> <token2>

You need the Docker CLI. This uses the JWTs to calculate one or more potential values of n; only one matches the value used by the server's key. For each potential value the script outputs a Base64-encoded PEM key in both X.509 and PKCS1 format, and a forged JWT signed with each key. To identify the correct key, send a request containing each forged JWT; only one is accepted by the server. Use the matching key to construct the algorithm confusion attack.

LAB (EXPERT): JWT authentication bypass via algorithm confusion with no exposed key.
