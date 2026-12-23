# Extraction: Salt Labs - Oh-Auth: abusing OAuth to take over millions of accounts (REAL)

- Vuln type / sub-variant: Missing/insufficient access-token VERIFICATION on the client side (token audience not checked) in the social-login flow -> account takeover at scale. The core "abusing other apps' tokens" / token-substitution class, found in production.
- Target type: Large consumer sites using "Log in with Facebook/Google" via the implicit/token flow: Grammarly, Vidio, Bukalapak (and the technique generalizes to many).
- Recon signal: The client receives an access_token from the social provider and sends it to its own backend to establish a session. Ask: does the client verify the token was issued FOR this client (aud/app id) and for the claimed user, or does it just call the provider's /me with whatever token it is given?
- Root cause: The client takes the user-supplied access_token and calls the provider's userinfo endpoint to get the email/id, then logs that user in, WITHOUT checking the token's audience (which app it was minted for). An attacker can mint a token for THEIR own malicious app (that the victim authorized, e.g. by visiting YourTimePlanner.com) and submit it to the target client; the target accepts it and logs the attacker in as the victim.
- Exploitation steps:
  1. Create a malicious site (YourTimePlanner.com) with its own Facebook/Google app; get victims to authorize it (grants an access_token scoped to the attacker's app but tied to the victim's identity).
  2. Take that victim access_token and submit it to the target client's social-login endpoint.
  3. Vidio and Bukalapak (via Facebook login) and Grammarly did not verify the token's audience, so they fetched the victim's email with the attacker-held token and logged the attacker in as the victim -> full account access.
- Bypasses used: token audience/app-id not validated (token substitution across apps).
- Impact: mass account takeover (millions of users across the affected sites).
- Bounty: disclosed/fixed (coordinated); no single bounty figure.
- One-line lesson: a client that authenticates users by accepting an access_token and calling /userinfo MUST verify the token was issued for ITS OWN client_id (audience) - otherwise any token the attacker obtains for the victim (via the attacker's own app) logs the attacker in as the victim. This is the real-world, at-scale version of PortSwigger's "abusing other apps' tokens".
- Prevention: validate the access token's audience/app-id and issuer before trusting its identity; prefer the authorization-code flow with server-side verification; use the id_token (OIDC) with aud/iss/nonce checks instead of a bare access token.
- Source: Salt Labs, Oh-Auth - Abusing OAuth to take over millions of accounts. https://salt.security/blog/oh-auth-abusing-oauth-to-take-over-millions-of-accounts
