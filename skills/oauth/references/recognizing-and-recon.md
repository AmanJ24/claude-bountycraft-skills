# Recognizing OAuth/OIDC and doing recon

## Spotting OAuth
"Log in with Google/Facebook/GitHub/Apple", "Connect your <provider> account", or any SSO button. The
flow's first request is always to the authorization endpoint:
```
GET /authorize?client_id=12345&redirect_uri=https://client-app.com/callback
    &response_type=code&scope=openid%20profile%20email&state=ae13d489 HTTP/1.1
Host: oauth-authorization-server.com
```
Parameters to read:
- `client_id`: the registered client.
- `redirect_uri`: where the code/token is returned (the #1 attack surface).
- `response_type`: `code` (authorization-code flow, code via browser then server-to-server exchange) or
  `token` (implicit flow, access token in the URL fragment).
- `scope`: requested permissions (e.g. `openid profile email`).
- `state`: CSRF token for the client (its absence is a strong tell).
- `nonce`: OIDC replay protection for the id_token.
- `code_challenge` / `code_challenge_method`: PKCE (S256 secure, plain weak).
- `response_mode`: query / fragment / form_post / web_message (switching it can change redirect_uri parsing).

## The three parties and two flows
- Client application (wants access), resource owner (the user), OAuth service (authorization server +
  resource server, e.g. /userinfo).
- Authorization-code flow: user consents -> code to redirect_uri -> client exchanges code+client_secret
  (+redirect_uri) server-to-server for an access token. The code transits the browser; the token does not.
- Implicit flow: user consents -> access token straight back in the URL fragment to redirect_uri. The
  token transits the browser (riskier). For login, the client then POSTs the identity/token to its backend
  to create a session.

## Recon the authorization server
From the authorization hostname, GET these (they return JSON config):
- `/.well-known/oauth-authorization-server`
- `/.well-known/openid-configuration`
Look for: `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, `jwks_uri`,
`registration_endpoint` (dynamic client registration -> SSRF surface), `request_uri` support,
`response_modes_supported` (web_message widens redirect_uri bypasses), `scopes_supported`,
`code_challenge_methods_supported` (is PKCE even offered), and any webfinger endpoint. Optional OIDC
features are where the server-side bugs live (see `token-validation-scope-and-oidc.md`).

## First-look checklist of tells
- No `state` -> CSRF / forced linking.
- `redirect_uri` you can append to or traverse -> code/token theft.
- `response_type=token` (implicit) -> fragment token leakage + trust-the-POST bypass.
- Client POSTs {email/id/token} to its own server to log in -> implicit auth bypass if unvalidated.
- Provider access token visible in the browser (callback JS, a token endpoint, localStorage) ->
  exposure + XSS pivot.
- Multiple IdPs -> mix-up. PKCE absent for a public client -> code interception.
- OIDC server exposes dynamic registration / request_uri / webfinger -> SSRF / enumeration.

## Flows and the two questions per flow
- Code flow: can I get the CODE (redirect_uri/open-redirect), and is the code bound to the client and the
  original redirect_uri on exchange?
- Implicit flow: can I get the TOKEN out of the fragment (open redirect/proxy/Referer), and does the
  client verify the token's audience and that it matches the claimed user before trusting it?
