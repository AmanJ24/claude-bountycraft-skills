# Token validation, scope, PKCE, token binding, and the OIDC server surface

Takeovers that come from the client/provider trusting something it should verify, plus the authorization
server's own attack surface.

## Access-token audience not validated (token substitution) - the big one
When a client authenticates users by taking an access token and calling the provider's `/userinfo`, it
MUST verify the token was issued for ITS OWN client_id (the `aud`). If not, an attacker mints a token for
the victim via a DIFFERENT (attacker-owned) app and submits it to the target client, which fetches the
victim's email and logs the attacker in as the victim. This is the Salt Labs "Oh-Auth" mass-ATO class
(Grammarly, Vidio, Bukalapak). Test: obtain an access token for the victim through your own OAuth app,
then present it to the target's social-login endpoint and see if it accepts it.
Fix: validate `aud`/app-id (and issuer); prefer the code flow with server-side verification, or an OIDC
`id_token` with `aud`/`iss`/`nonce` checks, over a bare access token.

## Access token exposed to the browser -> provider pivot
A provider access token meant for server-to-server use that is returned to the client (callback JS, a
`/provider-token` endpoint, localStorage) is a finding: chained with XSS or a session hijack it is stolen
and used to pivot into the victim's upstream account (GitHub/Azure/Slack) at scale (TruffleSecurity;
Mintlify breach). Weigh the granted SCOPES (email-only vs full repo). Fix: keep provider tokens server-
side, encrypted; never send them to the browser.

## Scope upgrade
- Code flow: register your own client, request a small scope, then add an extra `scope` on the token
  exchange (`grant_type=authorization_code&code=...&scope=openid email profile`); if the server does not
  validate against the original grant it issues the wider token.
- Implicit flow: after stealing a token, call `/userinfo` with an added `scope` param; if unvalidated you
  read more than was approved (as long as it stays within what the client was ever granted).

## PKCE downgrade / plain
PKCE (code_verifier/code_challenge) stops code interception for public clients. Bypass:
- **Downgrade**: if the server does not REQUIRE PKCE, start the flow without `code_challenge` and exchange
  the code without `code_verifier`.
- **plain method**: `code_challenge_method=plain` means verifier == challenge (no hashing); an attacker
  who sees the challenge knows the verifier.

## Token-binding and lifetime gaps (from HackTricks)
- Authorization code or refresh token NOT bound to the client_id -> use it from another client.
- "Everlasting" authorization code -> replay an old/unused code.
- No refresh-token rotation / reuse detection -> replay a refresh token.
- Sender-constrained tokens (DPoP / mTLS) not enforced -> bearer token usable anywhere.
- Provider **mix-up**: with multiple IdPs, start the flow with IdP A and complete against IdP B so the
  client confuses which provider issued the code (cross-provider confusion).
- Frontend-only SSO gates: inject identity into localStorage / spoof MSAL so a client that trusts client-
  side auth state logs you in. Clickjacking the consent dialog / `prompt=none` to obtain consent silently.

## JWT id_token / access-token attacks
If the id_token or access token is a JWT, the `jwt` skill applies in full: `alg:none`, RS256->HS256 key
confusion, `jwk`/`jku`/`kid` injection, missing `aud`/`iss`/`nonce`/`exp` validation. A JWT access token
that the resource server accepts with `alg:none` is a full auth bypass. Cross-ref `jwt`.

## OIDC authorization-server surface (Hidden OAuth attack vectors)
The server itself, via OPTIONAL OIDC features that take attacker URLs or input:
- **Dynamic Client Registration SSRF**: POST to the `registration_endpoint` with `logo_uri`, `jwks_uri`,
  `sector_identifier_uri`, or `request_uri` pointing at an internal host / cloud metadata; the server
  fetches it (CVE-2021-26715 MITREid Connect `logo_uri`). Cross-ref `ssrf`.
- **request_uri**: the authorization request references an external JWT request object the server fetches
  -> SSRF.
- **redirect_uri session poisoning**: framework autobinding (CVE-2021-27582) binds extra params into
  server objects, poisoning the stored redirect_uri/session.
- **webfinger** (`/.well-known/webfinger?resource=`): user enumeration ("all user names well-known") and,
  in ForgeRock OpenAM, LDAP injection via the resource param.
Always read `/.well-known/openid-configuration` to find which of these are enabled.

## Fixes
Validate token `aud`/`iss`/`nonce`/client binding; keep provider tokens server-side; validate scope
against the grant; require PKCE S256 for public clients; rotate/expire/bind codes and refresh tokens;
enforce sender-constrained tokens where used; lock down dynamic registration / request_uri / webfinger
and allowlist all URL-valued OIDC parameters.
