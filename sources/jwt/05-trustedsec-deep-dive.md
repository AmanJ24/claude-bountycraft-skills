# Keys to JWT Assessments - TrustedSec

Source URL: https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive
Scraped: 2026-12-24

---

- [Blog](https://trustedsec.com/blog)
- [Keys to JWT Assessments - From a Cheat Sheet to a Deep Dive](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive)

February 05, 2026

# Keys to JWT Assessments - From a Cheat Sheet to a Deep Dive

Written by
Aaron James


Application Security Assessment

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-Covers/KeysToJWTAssessments_WebHero.jpg?w=320&h=320&q=90&auto=format&fit=crop&dm=1769795560&s=170fb375540ffb09b3e33f112c295d14)

Table of contents

- [Cheat Sheet](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#CheatSheet)
- [New to JWTs? Learn Here.](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#New)
- [Detailed Implementation of JWT Attacks](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Implementation)
- [Determine Session Management Mechanism/Identify JWT](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Determine)
- [Information Gathering](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Gathering)
- [Required](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Required)
- [Signature Validation](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Validation)
- [Weak HMAC Secret](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Weak)
- [Signature Exclusion](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Exclusion)
- [Key Confusion](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Key)
- [Injecting jwk Values](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Injecting)
- [Injecting jku and x5u Values](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Values)
- [kid Attacks](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#kid)
- [Conclusion](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Conclusion)

Share

- [Share URL](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share URL")
- [Share via Email](mailto:?subject=Check%20out%20this%20article%20from%20TrustedSec%21&body=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share via Email")
- [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on Facebook")
- [Share on X](https://twitter.com/share?text=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on X")
- [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive&mini=true "Share on LinkedIn")

Share

- [Share URL](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share URL")
- [Share via Email](mailto:?subject=Check%20out%20this%20article%20from%20TrustedSec%21&body=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share via Email")
- [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on Facebook")
- [Share on X](https://twitter.com/share?text=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on X")
- [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive&mini=true "Share on LinkedIn")

_The [**Cheat Sheet**](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#CheatSheet) section is for quick reference._

_The [**Learn**](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#New) section is for those who have never touched the topic before._

_The [**Implement**](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive#Implementation) section is for more detailed descriptions of each Cheat Sheet item._

## Cheat Sheet

| **Session Management Cheat Sheet - JWT** |
| --- |
| **How are sessions managed?** | Bare minimum token(s) needed for sensitive request + find a test page |
| **JWT regex** | `[= ]eyJ[A-Za-z0-9_-]*\.[A-Za-z0-9._-]*` |
| **Gather Information** | Review token contents with JSON Web Tokens' request/response tab<br>Look for: **_exp_**, **_alg_**<br>Any other interesting claims e.g., ‘password’, ‘role’, etc. |
| **Required?** | What resources require the JWT? |
| **Signature Validation** | Remove or modify last few characters from signature |
| **\[HS256\] Weak HMAC Secret** | **Identify:**<br>- `jwt_tool.py <JWT> -C -d <DICTIONARY.txt>`<br>- `hashcat -a 0 -m 16500 jwt.txt wordlist.txt -r <path to hashcat>/rules/best64.rule`<br>**Exploit:**<br>JWT Editor Extension Tab:<br>- New Symmetric Key > Specify secret (paste discovered secret) > Provide ID > Generate > OK<br>JWT Editor Repeater Tab:<br>- Modify claims<br>- Sign > Select newly created key > OK |
| **Signature Exclusion ('none' Algorithm)** | Manually: Set **_alg_** to **_none_**, remove signature<br>JWT Editor Repeater Tab:<br>- Attack > 'none' Signing Algorithm > select a variation > OK<br>- Repeat for each variation |
| **\[RS256\] Key Confusion** | Identify public key (e.g., **_/.well-known/jwks.json_**)<br>JWT Editor Extension Tab:<br>- New RSA Key > Format as \[JWK or PEM\] > Provide an ID > Paste \[JWK or PEM\] key > OK<br>JWT Editor Repeater Tab:<br>- Attack > HMAC Key Confusion Attack > Select new RSA key > OK<br>In the event of failure, convert key format and repeat |
| **Injecting jwk** | JWT Editor Extension Tab:<br>- New RSA Key > Format as JWK > Generate > OK<br>JWT Editor Repeater Tab:<br>- Attack > Embedded JWK > Select generated key > OK |
| **Injecting jku/x5u** | JWT Editor Repeater Tab:<br>- Attack > Embed collaborator payload > select variation \[jku, x5u\] > OK<br>- Review Collaborator logs<br>  <br>**Exploit:**<br>- Host a public JWKS ( **_jku_**) or PEM ( **_x5u_**) and point JWT header parameter to it |
| **Injecting kid Values** | JWT Editor Extension Tab:<br>- New Symmetric Key > Generate<br>- Replace **_k_** value with "AA==" (Base64-encoded null byte) > OK<br>JWT Editor Repeater Tab:<br>- Replace **_kid_** parameter value with "../../../../../../../dev/null"<br>- Sign > Select HS256 Key > Don't modify header > OK |

## New to JWTs? Learn Here.

JWT stands for JSON Web Token and a token of this format might look similar to the following:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigA_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722990&s=ed8511abe83078f64cb7e18c3278a02e)

Technically speaking, JWT is an umbrella term that includes two types of tokens, JSON Web Signature (JWS) and JSON Web Encryption (JWE). JWEs are encrypted and signed to prevent tampering and prevent reading of the embedded values. JWS on the other hand is only signed to prevent tampering but can be decoded to view the plaintext values held by the token. By far, the most common way JWTs are used is in the form of a JWS, the signed version that can be decoded. The distinction between JWT and JWS is not often made, with JWEs being somewhat rare. This post will likewise use the JWT and JWS terms interchangeably.

The token is made up of three distinct parts, all separated by a period: the header, the payload, and the signature.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigB_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722990&s=aae2d0ff23246af5ae2c53d40c92014f)

These parts are Base64-encoded key-value pairs (called 'claims' in the payload, 'parameters' when in the header) represented in JSON format that contain useful information. The header includes parameters related to the cryptography used to sign the token. In this example, the **_alg_** claim says the signature will be based on the Hash-Based Message Authentication Code (HMAC) SHA-256 algorithm.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigC_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722991&s=f7c6d7ed41f9be67955d22147f6a21fc)

The payload contains the useful information the token is trying to convey. Here, some details are included to identify the user, when the token was issued, and when it expires. However, a JWT could contain a variety of other information the application might want to leverage when dealing with individual users.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigD_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722991&s=d133d9be40ca6aede27f30653c200429)

Lastly, the signature is the product of a cryptographic operation on the header and payload and is used to ensure the data has not changed since the token was issued. The signature, again, is created using the algorithm specified in the header. Tokens are signed using symmetric algorithms, where one is used to sign and verify the token, and the other is asymmetric algorithms, which use a private key to sign the token and a public key to verify the token.

Here’s a view of the Base64-encoded value and the decoded values from [https://jwt.io](https://jwt.io/):

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig01_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722960&s=511cdf221a24e0fb61fb46f2e62e6cb7)Figure 1 - Decoded Token via jwt.io

Here’s a view of that same JWT being used in an HTTP request, which is how JWTs will likely be handled by a penetration tester:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig02_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722962&s=bbaa5425b2804fbe7559c4acd32f4014)Figure 2 - JWT in HTTP Request

What are they used for? As in the screenshot above, web applications often use JWTs for authorization and stateless session management. Stateful session management and why it matters have been discussed in greater detail in our [previous blog about cookies](https://trustedsec.com/blog/appsec-cheat-sheet-session-management), but many of core principles also apply to stateless session management using JWTs.

Stateless session management serves the same purpose as more traditional stateful session management: identify a user and determine if they should have access to a web resource. However, with stateless session management, the server doesn’t have to keep track of user sessions. Instead, the token is created and cryptographically signed, given to the user, and from then on it is implicitly trusted (assuming the signature is validated by the server, which ensures the token hasn’t been changed at all).

JWTs are also small and self-contained strings, which is beneficial from a performance perspective because they can be sent with little data overhead. They also include everything that needs to be communicated inside them. This means no back-end communication or database interactions are required.

Another benefit is the ability for distributed systems to be able to leverage the token. If those systems can properly validate the signature, they will not need to communicate with a centralized resource.

The theme for JWT advantages is 'less work and faster.'

However, there are trade-offs for these benefits. Once a token is issued, it generally cannot be revoked. The server that receives it will continue to consider it valid because the token itself, as discussed, is implicitly trusted if the signature passes validation. They do, however, have expiration claims that define a timeframe the token is valid for, and after that expiration the JWT should no longer be accepted. Keeping these expiration timeframes relatively limited does help, but if a user logs out or access is changed, there will likely be a period where the token will continue to be valid before expiry.

Also, there are fewer built-in protections against theft when compared to cookie security attributes like Secure and HttpOnly. If JWTs are stored insecurely, like in the browser’s Local Storage or Session Storage, they are as vulnerable to theft through JavaScript attacks as a session cookie without HttpOnly set.

There are a lot of excellent resources available to learn more about JWTs and how to attack them. Some good options are:

- [https://auth0.com/docs/secure/tokens/json-web-tokens](https://auth0.com/docs/secure/tokens/json-web-tokens)
- [https://datatracker.ietf.org/doc/html/rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)
- [https://portswigger.net/web-security/jwt](https://portswigger.net/web-security/jwt)

## Detailed Implementation of JWT Attacks

The goal of attacks against JWTs is usually to modify the claims within the token payload to values that grant additional access or privileges. However, effective testing of JWTs requires the right tools.

Within **_Burp Suite_** there are several extensions that streamline the various tests, with the **_JWT Editor_** extension seeming to be the most fully featured. The [walkthroughs here](https://github.com/portswigger/jwt-editor) will mostly leverage that extension, but consider using the others if you see fit.

Other than these, [**_JWT\_Tool_**](https://github.com/ticarpi/jwt_tool) has many of the same features as well as walkthroughs and guidance on testing JWTs. You can find the [Attack Methodology here.](https://github.com/ticarpi/jwt_tool/wiki/Attack-Methodology)

To practice these attacks, I've written a vulnerable application that implements the various vulnerabilities through command line flags. That code is found on [GitHub with installation instructions](https://github.com/aaroncjames/jwt_lab/blob/main/src/utils/jwtHandler.js).

Other attacks against vulnerable applications can be practiced through PortSwigger Web Security Academy labs that demonstrate these issues, as well as intentionally vulnerable web applications. For instance, [OWASP’s Juice Shop](https://github.com/juice-shop/juice-shop) also uses JWTs.

## Determine Session Management Mechanism/Identify JWT

When beginning any session management testing, you need to identify which token(s)/cookie(s)/header(s) are required to make an authorized request. Find an application request that returns sensitive information, particularly if that request is specific to a user, like profile data. Remove cookies or tokens one at a time until access is denied. Skip over this value and continue the process until the request is narrowed down to the required tokens or values.

JWTs are very often sent as Bearer tokens in the authorization header of a request but may show up elsewhere in headers or cookies as well. Running certain **_Burp Suite_** extensions will also highlight requests that contain a JWT.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig03_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722963&s=c8309c418b22193d0598b74021f81538)Figure 3 - JWT Editor Highlights JWTs in Use

When extensions are not run or fail to identify a token, a regex search in **_Burp Suite_** will return all requests that contain JWTs, depending on your other search criteria. Go to **_Target > Site map > right-click target host > Engagement tools > Search_**. Check the 'regex' box in search options and include the desired regex in the search box.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig04_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722965&s=642948ef0503ad572d6496aabbe86d6d)Figure 4 - regex Search Returns Requests With JWTs

Configuring the search for just response headers will probably show you only JWTs being issued, so tailor the criteria to your needs. Some regex to try:

- `[= ]eyJ[A-Za-z0-9_-]*\.[A-Za-z0-9._-]*`
- `eyJ[a-zA-Z0-9_-]+?\.[a-zA-Z0-9_-]+?\.[a-zA-Z0-9_-]+`
- `[= ]eyJ[A-Za-z0-9_\/+-]*\.[A-Za-z0-9._\/+-]*`

## Information Gathering

Decode the JWT to review claims and parameters to identify any useful or interesting information. Tokens can be Base64 decoded to reveal the contents, but there are convenient options to make them easily readable.

The **_JWT Editor_** extension allow tokens to be decoded in a dedicated request or response tab:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig05_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722967&s=b690c70e46f779d5cfaeef6bca6ce957)Figure 5 - JWT Editor Request Tab

**_JWT\_Tool_** can do the same thing, and the syntax is simple:

```php-template
python3 jwt_tool.py <PUT YOUR TOKEN HERE>
```

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig06_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722968&s=1d84ee224f4a7eaf21d7bf7086c8e076)Figure 6 - JWT\_Tool Decoding a JWT

Collect what information you can from the decoded token. The question with session management is always going to be how does the application know who I am or that I’m allowed to access this? That information should be in the JWT, and it is what we are going to try to subvert. Ultimately, we’d like to forge a token, and looking at the above **_token_**, **_id_**, **_username_**, **_email_**, and **_role_** could be lucrative claims to target.

Good information to collect at this stage is also how long the token will remain valid, and that is typically in the **_exp_** claim. The token above, issued by the OWASP Juice Shop application token, doesn’t have an **_exp_** claim, which may mean the token never expires.

Also take note of the **_alg_** claim; this is the algorithm used to sign the token and will inform and help shape future attack attempts. Here it is as RS256, an asymmetric algorithm.

Even if the JWT implementation ends up being secure, the information in the token may still be useful elsewhere during testing. For instance, this Juice Shop token has some interesting-looking claims, like **_password_** and **_totpSecret_** at a minimum, and those may end up contributing to attacks that are not specifically tied to session management.

## Required

To begin active testing, we want to know if the token is actually required to gain access to sensitive resources, and what resources specifically. For instance, is it possible the JWT is only used for API endpoints and other application resources are accessed with a separate cookie value?

Occasionally a token may be repeated. In the case of Juice Shop, it is the **_token_** cookie value and not the authorization header value that is used. Failing to recognize this will confuse testing, so ensure the correct token is targeted.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig07_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722968&s=f232fee8a8136379adc1cf6e21d384a8)Figure 7 - Which Token is Used?

## Signature Validation

The JWT signature verifies that the contents of the token have not been modified from the time the token was issued. The server must validate the signature before processing any claims within the token payload to ensure the claims remain valid. If the server fails to validate the token signature, claims can be arbitrarily modified, and the application will be vulnerable to maliciously crafted tokens that allow unauthorized access to resources.

To test this, the last few characters from the JWT signature can be deleted and sent to the server in an otherwise normal request. If the response content is different or an explicit error is returned, the signature is being validated.

In some cases, signatures are validated for length, not content, so modifying the last few characters within the Base64 character set instead of deleting them may work as well. However, if the response content is identical to previous requests with the valid signature, then the signature is not validated. At this point claims can be modified within the token arbitrarily to exploit the application.

At a high-level, these are steps to test signature validation:

| **Signature Validation Testing** |
| --- |
| **Goal:** | Verify whether the server validates JWT signatures |
| **Step 1:** | Remove or modify the last several characters from the token signature |
| **Step 2:** | Send token with malformed signature and verify response content |
| **Success:** | Server allows access to sensitive resources with forged token |
| **Failure:** | Server rejects forged token, often with explicit 401 Unauthorized response code |
| **Exploit:** | Modify available claims to gain illicit access |

The companion code by default will correctly validate the JWT signature. Any modifications will result in a 401 Unauthorized response.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig08_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722971&s=c240e2b6af50e067a0ddd0fb064bc43a)Figure 8 - Signatures Correctly Validated (Test Failure)

However, running the companion app with the **_--disable-validation_** flag will skip signature validation steps. The last several characters were modified arbitrarily within a **_Repeater_** request and the request was sent to the server, resulting in access to protected data.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig09_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722972&s=4e70888e90c4d9bad7364d3465a09fda)Figure 9 - Arbitrarily Modified Token

**Exploitation**

This tells us the token signature is not being validated, yet it is still accepted, as evidenced by the valid data being returned. A simple way to exploit this further is to intercept a request or send to **_Repeater_** and edit claims directly in JWT's tab when an extension like **_JWT Editor_** is loaded. Claims can be quickly modified in this tab and changes applied before sending the request.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig10_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722973&s=a27709d54f4e0df76f405e725d5dacf8)Figure 10 - Quickly Editing Claims in JWT Editor

Without validation the claims can be modified at will to impersonate other users and gain unauthorized access to administrative functionality or data.

## Weak HMAC Secret

This testing is valid for HMAC-based signatures (HS256, HS384, HS512). Skip this if the **_alg_** claim starts with **_RS_**.

JWT signatures can be generated in two broadly distinct ways, with asymmetric or symmetric keys. When using asymmetric keys, a secret private key is used to create the signature, and a public key can be used to validate the signature. However, symmetric algorithms like HS256 create a signature using a single key, and that same key is used to validate the signature. From an attacker’s perspective, this is useful because many guesses can be made offline, meaning no requests are sent anywhere. With enough time and resources, the secret key could be guessed if it is weak. If an attacker is successful and a key is guessed, arbitrary tokens can be created and signed with that key, and the receiving server will believe the JWTs are valid.

| **Weak HMAC Secret Brute-Force Steps** |
| --- |
| **Goal:** | Identify weak HMAC secret using brute-force cracking techniques |
| **Step 1:** | Confirm **_alg_** is HMAC-based (HS256, HS384, HS512) |
| **Step 2:** | Provide token to cracking software ( **_JWT\_Tool_**, **_hashcat_**) and review results |
| **Success:** | Brute-force cracking tool reports secret key |
| **Failure:** | Brute-force cracking tool fails to identify secret key |
| **Exploit:** | JWT Editor Extension Tab:<br>- New Symmetric Key > Specify secret (paste discovered secret) > Provide ID > Generate > OK<br>JWT Editor Repeater Tab:<br>- Modify claims<br>- Sign > Select newly created key > OK<br>- Send |

Running the companion app with the **_--weak-secret_** flag will sign tokens with a very weak HMAC secret. For this type of testing, confirm symmetric keys are in use. The **_alg_** claim will be HS256, HS384, or HS512 (other algorithms will use asymmetric public/private keys). Like this:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigE_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722992&s=971fc402782a8b2a7dc66aa5c290f797)

Try to brute-force the HMAC secret with **_JWT\_Tool_** with a dictionary file. **_JWT\_Tool_** has a few lists of common keys included on GitHub, and these may be expanded as you see fit.

```php-template
python3 jwt_tool.py <PUT THE JWT HERE> -C -d <YOUR DICTIONARY FILE>
```

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig11_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722974&s=2d123d338fdb3e81c56c447e0af3ba0c)Figure 11 - Nailed it.

Something similar can be done with **_hashcat_**:

```css
hashcat -a 0 -m 16500 jwt.txt wordlist.txt
```

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig12_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722974&s=ca48a906f753b9023f069a3370d5f3af)Figure 12 - hashcat Cracking JWT HMAC Key

If **_hashcat_** does not initially return the token's secret, consider running rule-based attacks as well. This attack mode will modify, cut, or extend the words in a provided list to create similar words, increasing the likelihood the secret key is found.

```css
hashcat -a 0 -m 16500 jwt.txt wordlist.txt -r <path to hashcat>/rules/best64.rule
```

Password cracking is its own beast, and there is a lot to tinker with here, but `best64.rule` or `rockyou.rule` are good starting points for rule-based attacks.

**_Burp Suite_** is also doing some passive analysis to find weak keys, and that gets reported as a finding.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig13_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722975&s=f1aafc05928b7282ea145750feceb817)Figure 13 - Passive Burp Suite Finding

**Exploitation**

Within the **_JWT Editor_** extension tab, select New Symmetric Key, specify the secret that was cracked, name the key something sensible, and select Generate.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig14_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722976&s=aa6ad11125bd49bad53407aa970800aa)Figure 14 - Create a New Symmetric Key

With this key generated, the token can be modified JSON Web Token request tab. Re-sign the token by choosing Sign, select the sensibly named key, and click OK.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig15_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722977&s=2603fff9584096dad41f99fbf3675de6)Figure 15 - Sign Request With Cracked Key

Now the request will be signed with the cracked key and be accepted as valid by the server.

**Weak HMAC Secret Troubleshooting**

If cracking software like **_JWT\_Tool_** and **_hashcat_** cannot find the JWT secret, it may be because the secret is long and complex enough to make cracking infeasible with commonly available hardware. But before giving up on the effort, ensure the dictionary wordlist is large and you've applied some modifying rules to increase the likelihood of success.

## Signature Exclusion

RFC 7519 includes a provision for ‘unsecured JWTs’ ( [https://datatracker.ietf.org/doc/html/rfc7519#section-6](https://datatracker.ietf.org/doc/html/rfc7519#section-6)), tokens that are secured in some other way and do not need a cryptographic signature to ensure validity. Within the header of an unsecured JWT, the **_alg_** claim would have a value of **_none_**, and the JWT would have no signature.

This can introduce security issues because when a server receives a JWT, the server must first read the algorithm used to sign the token before the server can use that algorithm to validate the token. If the server accepts unsecured JWTs, an attacker can modify an otherwise legitimate JWT to be an unsecured JWT with arbitrary claims.

To check if the server is improperly configured to accept the **_none_** algorithm, replace the **_alg_** parameter value with **_none_** and remove the signature from the JWT.

These are the high-level steps to perform a signature exclusion attack:

| **Signature Exclusion Attack** |
| --- |
| **Goal:** | Verify whether the server accepts unsecured JWTs ( **_none_** algorithm) |
| **Step 1:** | Set **_alg_** parameter value to **_none_** |
| **Step 2:** | Remove signature |
| **Step 3:** | Send and review response |
| **Success:** | Server allows access to sensitive resources with forged token |
| **Failure:** | Server rejects forged token, often with explicit 401 Unauthorized response code |
| **Exploit:** | Modify available claims to gain illicit access |

Running the companion app with the **_--allow-none_** flag will permit unsecured JWTs to be considered valid by the server.

OWASP’s Juice Shop is likewise vulnerable to signature exclusion attacks and can be used to demonstrate or practice the attack.

**_JWT Editor_** has built-in attacks for the **_none_** algorithm that can be launched in the JSON Web Token request tab. Click **_Attack > 'none' Signing Algorithm > select a version of 'none' > OK_**.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig16_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722978&s=a2d21835f7bb18b4af7b762ac46568a0)Figure 16 - 'none' Algorithm Signing Attack

There are multiple versions of 'none' in case the server accepts or prevents a specific case.

This can also be done manually by setting the **_alg_** claim to **_none_** and removing the signature altogether. Either way, the raw JWT will look like the one below. Notice the trailing period.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig17_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722980&s=91f690514e47a1eb294bfe56d8ce06d8)Figure 17 - 'none' and No Signature Accepted

If the server accepts one of these requests with the modified JWT, this means the server is accepting unsigned tokens that can be manipulated by the client. Claims can be modified arbitrarily, likely allowing unauthorized access to data or resources depending on what claims are available to be modified. These claims can be modified directly and sent to the server following the same steps used while identifying the vulnerability.

**Signature Exclusion Troubleshooting**

A common mistake during this testing is leaving off a trailing period that normally separates the payload from the signature. Even though there is no signature, the period is still required as a delimiter. A properly formatted token should look like this:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigF_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722993&s=e383afa55fad6eb760e6126cdfc4a670)

Additionally, the server may reject tokens using an explicit list of unacceptable algorithms, such as **_none_**. Varying the case of the spelling, such as **_None_**, **_NONE_**, or **_nOnE_**, may bypass this restriction.

## Key Confusion

JWTs can be signed with algorithms that broadly fit into one of two categories—those that use symmetric keys and those that use asymmetric key pairs. Algorithms using a symmetric key use the same key to create the signature as well as verify signatures of received tokens, such as HS256. Algorithms that use asymmetric key pairs, on the other hand, use one key (a private key) to create the signature and another (a public key) to verify received tokens have not been tampered with, a common example being RS265.

If an application expects the RS256 algorithm to be the only algorithm in use, it may assume all tokens were signed with the private key, and so blindly checks the validity of all received tokens with the public key. This would work fine for legitimate tokens.

However, an attacker could create a new JWT and sign it with a symmetric key algorithm, like HS256, and use the server’s public key to do so. In such a scenario, when the server receives the token, the typical process of validating tokens will be followed, which is to use the public key to validate the token. In this attack, the JWT will be considered valid because the public key matches the key used by the symmetric key algorithm to sign the token.

To conduct a key confusion (or this can be called an algorithm confusion) attack, a public key needs to be found and then the RS256 token needs to be re-signed using that public key and a symmetric key algorithm like HS256.

| **Key Confusion Attack Steps** |
| --- |
| **Goal:** | Re-sign an RS256 token with HS256 and the public key |
| **Step 1:** | Identify public key, either in JWK or PEM format |
| **Step 2:** | JWT Editor Extension Tab:<br>- New RSA Key > Format as \[JWK or PEM\] > Provide an ID > Paste \[JWK or PEM\] key > OK |
| **Step 3:** | JWT Editor Repeater Tab:<br>- Attack > HMAC Key Confusion Attack > Select new RSA key > OK |
| **Step 4:** | Send and review response |
| **Success:** | Server allows access to sensitive resources with forged token |
| **Failure:** | Server rejects forged token, often with explicit 401 Unauthorized response code<br>Convert the discovered public key to the other format (either JWK or PEM) and repeat |

Running the companion app with the **_--alg-confusion_** flag will permit/enable key/algorithm confusion attacks.

The first step is to find a potential public key. One potential way of doing this is to look for common application paths that host public keys. Having public keys available allows distributed systems to validate the JWT as well.

Try identifying public keys through file and directory brute-forcing. Some common application paths that host public keys are:

- **_/.well-known/jwks.json_**
- **_/.well-known/keys_**
- **_/.well-known/openid-configuration_**
- **_/api/.well-known/jwks.json_**
- **_/api/.well-known/openid-configuration_**
- **_/api/keys_**
- **_/api/v1/keys_**
- **_/auth/.well-known/jwks.json_**
- **_/auth/.well-known/openid-configuration_**
- **_/auth/keys_**
- **_/certs_**
- **_/common/discovery/keys_**
- **_/jwks_**
- **_/jwks.json_**
- **_/jwks\_endpoint_**
- **_/jwt.pem_**
- **_/jwt.pub_**
- **_/keys_**
- **_/oauth2/jwks_**
- **_/oauth2/keys_**
- **_/oauth2/v1/keys_**
- **_/openid-configuration_**
- **_/openid/connect/jwks.json_**
- **_/public-cert.pem_**
- **_/public-keys_**
- **_/public.pem_**
- **_/public\_keys_**
- **_/publickey_**
- **_/rsa/public.key_**
- **_/v1/keys_**

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig18_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722981&s=07388a6fd3038a9dfe637c016507de42)Figure 18 - Public Key Discovered Through Brute-Force

Some other ideas may be to look at the token itself to see if there are **_jku_** or **_x5u_** header parameters containing URLs that point to the location of the public key. Otherwise, perhaps the tokens are signed with the web server's TLS private key and the X.509 certificate can be used as the public key. [Read more about finding public keys here](https://github.com/ticarpi/jwt_tool/wiki/Finding-Public-Keys).

A quick note on keys is that they are generally formatted in one of two ways: JWKS or PEM. A JWKS is a JSON Web Key Set, and within that set is a JWK, a JSON Web Key. An example JWKS looks like the following, with the JWK highlighted in red:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigG_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722993&s=4cbabefae65f4ecee0191a3becdd508b)

I make the distinction between the JWKS and the JWK it contains because sometimes you need one, and other times you'll need the other, so it is important to pay attention.

A PEM formatted key will look like this:

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/FigH_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722994&s=13a3d4c6fc8f902d1c15c293a44781de)

Once a public key is found, it can be used to sign a forged token. However, the format of the key used to sign the token will need to be the same as the format of the key the server is using to validate the token. These formats will often be either JWKS or PEM, and because it won't be known what format the server is using, both can be tried.

In the case of the companion app, the JWKS is available at **_/.well-known/jwks.json_**. We can attempt to forge a token by creating a new RSA key with the JWK, changing the **_alg_** claim to HS256, and re-signing the token.

**_JWT Editor Extension Tab > New RSA Key > Format as JWK > Provide an ID > Paste key > Ok_**

In a **_JWT Editor_** Repeater tab, load the HMAC Key Confusion Attack.

**_JWT Editor Repeater Tab > Attack > HMAC Key Confusion Attack > Select new RSA key > OK_**

This, however, will result in a 401 Unauthorized failure because the server requires the token to be signed with the public key in PEM format instead. Converting between JWKS and PEM (or vice versa) is simple, and there are a variety of tools available to do so. A simple script can also be made to do the conversion.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig19_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722982&s=4c1d804a687249320bba84fe1681f0d3)Figure 19 - JWKS-to-PEM Conversion

Now create an RSA key again, this time in PEM format.

**_JWT Editor Tab > New RSA Key > Format as PEM > Provide an ID > Paste Key > OK_**

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig20_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722982&s=d6889a3b0b2132d2d22ab391dd70d9bb)Figure 20 - Creating a New RSA Key in PEM Format

Now in the JSON Web Token request tab you can modify the JWT by selecting **_Attack > HMAC Key Confusion_**.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig21_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722983&s=e7481a1ba9305384a013c019173b6a47)Figure 21 - Re-Signing JWT With Public RSA Key as Symmetric Key

**Key Confusion Troubleshooting**

If you're using a wordlist to scan for public key endpoints using **_Burp Suite Intruder_**, make sure it isn't URL-encoding characters you don't want it to, as it does that by default in **_Intruder_**. Also, when copying a JWKS into **_JWT Editor_** to make a new key, copy just the key object, not the key container.

Additionally, the key will have to match what the server is expecting exactly; any differences like trailing new lines will cause a failure. The HMAC Key Confusion Attack has an option to remove trailing new line characters, so try this or anything similar you can think of before moving on.

## Injecting jwk Values

An attacker can create their own key pair and include the public key in a JWK in a token header within the aptly named **_jwk_** parameter. The token could then be signed with the attacker’s private key. When the server receives the token, it will verify the signature using the public key embedded in the **_jwk_** parameter and accept the token, and any claims within it, as valid.

| **jwk Injection Attack Steps** |
| --- |
| **Goal:** | Coerce server into accepting a self-signed JWT by including an attacker-controlled public key in the **_jwk_** header parameter |
| **Step 1:** | JWT Editor Extension Tab:<br>- New RSA Key > Format as JWK > Generate > Ok |
| **Step 2:** | JWT Editor Repeater Tab:<br>- Attack > Embedded JWK > Select generated key > OK |
| **Step 3:** | Send and review response |
| **Success:** | Server allows access to sensitive resources with forged token |
| **Failure:** | Server rejects forged token, often with explicit 401 Unauthorized response code |
| **Exploit:** | Modify available claims to gain illicit access |

Running the companion app with the **_--jwk-injection_** flag will cause the server to accept a JWK in the JWT header as a valid public key.

The point of this attack is to sign a token with an attacker-controlled private key, then instruct the server to validate a token using the corresponding public key. The server is instructed to do this by providing a key in JWK format in the **_jwk_**header claim.

Begin this attack by creating a new RSA key.

**_JWT Editor Extension Tab > New RSA Key > Format as JWK > Generate > Ok_**

Make a note of the ID that is automatically generated. Now within a **_JWT Editor_** request tab, embed the JWK.

**_Attack > Embedded JWK > Select generated key > OK_**

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig22_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722985&s=d32865f7da5277d714358a1e1981ffa7)Figure 22 - Embedded JWK Used to Validate Token

## Injecting jku and x5u Values

Other header parameters supported by JWTs are the **_jku_** and **_x5u_** parameters. These point to the locations of the public key and instruct the server to request those to validate the token. If these URLs are not strictly validated against a list of known-good URLs, an attacker may be able to entice an application into fetching an attacker-controlled public key. In that event, a token signed with the corresponding attacker-controlled private key would be considered valid.

| **jwk/x5u Injection Attack Steps** |
| --- |
| **Goal:** | Coerce server into accepting a self-signed JWT by including an attacker-controlled URL in the **_jwk_** or **_x5u_** header parameter that points to a public key. |
| **Step 1:** | JWT Editor Repeater Tab:<br>- Attack > Embed Collaborator Payload > select jku or x5u > OK<br>- (JWT header has been modified and now includes a Collaborator URL) |
| **Step 2:** | Send modified token to application server |
| **Step 3:** | Review Collaborator logs for request |
| **Success:** | Application server sends request for Collaborator URL |
| **Failure:** | Collaborator URL is not requested |
| **Exploit:** | Host a remote JWKS ( **_jku_**) or PEM ( **_x5u_**) and point the header parameter to that URL |

Running the companion app with the **_--jku-injection_** or **_–x5u-injection_** flag will cause the server to request a valid public key from the provided URL.

Testing for this vulnerability is relatively simple with the **_JWT Editor_** extension. With a base request in **_Repeater_**, click **_Attack > Embed collaborator payload_** and send it. If this test causes the server to reach out to the **_Collaborator_** endpoint, it means the server is processing the **_jku_** or **_x5u_** header claim and reaching out for a key.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig23_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722986&s=2d75e7dd0f8f84b60ade3f27c3a84434)Figure 23 - Collaborator URL in jku Injected Into JWT Header

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig24_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722987&s=793028b2656c8e69bf9a1e57a6f9e466)Figure 24 - Successful Collaborator Interaction

To exploit this flaw, a valid public key will need to be hosted in a network-accessible location, in either JWKS ( **_jku_**) or PEM ( **_x5u_**) format. Tokens will need to be signed using the corresponding private key. That complete process is skipped for brevity here, but the **_Collaborator_** test is sufficient to demonstrate the issue.

## kid Attacks

The **_kid_** parameter in a JWT header specifies the ID of the key that should be used to verify the token signature. If this **_kid_** value is not validated and is used to load the key dynamically, several security issues may arise. In some cases, the **_kid_** value may be a filename, and modifying this value could lead to path traversal. JWTs signed with symmetric keys could be validated against files with known or predictable contents.

| **\[HS256\] kid Injection Attack Steps** |
| --- |
| **Goal:** | Leverage a path traversal in the **_kid_** header parameter to coerce the server into a predictable file as a symmetric key, verifying the self-signed JWT |
| **Step 1:** | JWT Editor Extension Tab:<br>- New Symmetric Key > Generate<br>- Replace **_k_** value with "AA==" (Base64-encoded null byte) > OK |
| **Step 2:** | JWT Editor Repeater Tab:<br>- Replace **_kid_** parameter value with "../../../../../../../dev/null"<br>- Sign > Select HS256 Key > Don't modify header > OK |
| **Step 3:** | Send and review response |
| **Success:** | Access to sensitive data with forged token |
| **Failure:** | 401 Unauthorized |
| **Exploit:** | Modify available claims to gain illicit access |

Running the companion app with the **_--kid-injection_** flag will cause the server to load a file from the filesystem with the name of the **_kid_** value.

This attack takes advantage of a path traversal pointing to a known file with predictable contents when the server dynamically loads a keyfile based on an attacker-supplied **_kid_**. The goal is to use those predictable file contents as a symmetric key.

To do this, create a new symmetric key in the **_JWT Editor_** extension tab. After generating a new key, update the **_k_** value with a value of "AA==". This is the Base64-encoded null byte. Click OK to save the key.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig25_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722988&s=a53c7bb6eef37924f9636abb57f337e6)Figure 25 - Base64-Encoded Null Byte Used for Key

In the **_JWT Editor_** subtab in **_Repeater_**, modify the **_kid_** header parameter to reflect the "../../../../../../../dev/null". This file will always be empty in Unix systems, so the response will be predictable.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/JWTCheatSheet_AaronJames/Fig26_AaronJames_JWTcheatsheet.png?w=320&q=90&auto=format&fit=max&dm=1769722989&s=7eb0cc83b469e1806bf7b5863d5f001c)Figure 26 - Path Traversal in kid Claim

Lastly, sign the token with the previously created symmetric key and the 'Don't modify header' option selected. If the application is using a **_kid_** to dynamically load a symmetric key, and that process is vulnerable to path traversal, JWTs can be arbitrarily forged.

Alternatively, asymmetric JWTs could be forged by pointing to an attacker-supplied public key on the filesystem, if an attacker has the ability to introduce files and identify their path through a file upload or similar means.

## Conclusion

JWTs are a primary means of ensuring user authorization in web applications, and flaws in their implementation can have devastating effects on confidentiality and integrity of business-critical data. Potential vulnerabilities must be well understood and thoroughly and consistently assessed during web application penetration testing to ensure the application does not allow unauthorized access to sensitive resources.

Share

- [Share URL](https://trustedsec.com/blog/keys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share URL")
- [Share via Email](mailto:?subject=Check%20out%20this%20article%20from%20TrustedSec%21&body=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share via Email")
- [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on Facebook")
- [Share on X](https://twitter.com/share?text=Keys%20to%20JWT%20Assessments%20-%20From%20a%20Cheat%20Sheet%20to%20a%20Deep%20Dive%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive "Share on X")
- [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fkeys-to-jwt-assessments-from-a-cheat-sheet-to-a-deep-dive&mini=true "Share on LinkedIn")