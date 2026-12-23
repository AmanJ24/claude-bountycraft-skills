---
name: oauth
description: Use when an application logs users in or connects a third-party account with OAuth 2.0 or OpenID Connect ("log in with Google/Facebook/GitHub", a /authorize or /auth request carrying client_id, redirect_uri, response_type, scope and state, or a /.well-known/openid-configuration endpoint) and you want to take over accounts or steal tokens. Covers redirect_uri validation flaws (prefix/subdirectory, append, path traversal /callback/../, %2f, subdomain and suffix, unanchored regex, localhost prefix, duplicate-parameter pollution, response_mode switching) leading to authorization-code or access-token theft, open-redirect and proxy-page (web-message / postMessage / XSS / Referer) chaining to exfiltrate the code or token, implicit-flow token leakage via fragment in history / Referer / JavaScript / logs, implicit-flow authentication bypass where the client trusts an unvalidated identity POST, missing or weak state enabling CSRF, forced OAuth profile linking and login CSRF, flawed scope validation and scope upgrade, unverified-email and pre-authentication account linking, access-token audience not validated (token substitution / abusing another app's token, the Salt Labs "Oh-Auth" mass takeover), access tokens exposed to the browser and pivoting into the upstream provider, PKCE downgrade and plain-method, provider mix-up, token-binding gaps, and OIDC server-side surface (SSRF via dynamic client registration logo_uri/jwks_uri/request_uri/sector_identifier_uri, redirect_uri session poisoning, webfinger enumeration/injection). Cross-references JWT for id_token/access-token signature attacks. Research/methodology only: it does not send requests to live targets.
---

# OAuth 2.0 / OIDC vulnerabilities

Synthesized from ~15-20 writeups and references (PortSwigger Web Security Academy's OAuth topic and its
lab ladder; Michael Stepankin's "Hidden OAuth attack vectors" PortSwigger Research; HackTricks'
OAuth-to-account-takeover catalogue; Salt Labs' real "Oh-Auth" mass takeover; PayloadPlayground;
TruffleSecurity's real mishandled-token research; DecryptionDigest; and a real open-redirect token-theft
lab walkthrough). Every pattern traces to `sources.md`.

**The one idea:** OAuth lets a user grant a client app limited access to their account at a provider,
without sharing a password. Used for login (SSO), the client ends up trusting a **code or token that
travels through the user's browser**, and trusting an **identity** derived from it. The spec is loose and
most security is optional, so the whole surface reduces to three questions:
- **Can I steal the code/token?** If `redirect_uri` validation is weak (or an on-site open redirect /
  proxy page exists), the code or token is delivered to an attacker instead of the client.
- **Can I forge or replay the flow?** If `state` is missing, the authorization response is CSRF-able:
  force-link the attacker's social identity onto the victim's account, or log the victim into the
  attacker's account.
- **Does the client/provider trust something it should verify?** An access token whose **audience** is
  not checked (any token for the victim logs the attacker in), an unverified **email** that matches a
  victim, an upgraded **scope**, a token that reached the **browser**, or an OIDC server fetching an
  attacker **URL** (SSRF) - each is a takeover.

**Exploit = steal the code/token, forge/replay the flow, or exploit unverified trust (audience / email /
scope / token-binding) -> account takeover.** OAuth's own crypto is rarely the bug; the implementation's
validation gaps are.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Stealing a code
or token, forcing an account link, or an OIDC SSRF all hit real accounts and real infrastructure, so prove
any of this only on a sanctioned lab (PortSwigger) or an authorized target, use only your own test/victim
identities, and keep OAST/SSRF payloads non-destructive and in scope. See `../../CLAUDE.md`.

**Scope boundary:** this skill is "abuse the OAuth/OIDC flow to take over an account or steal a token".
The pieces it leans on belong to sibling skills: the on-site **open redirect** / proxy gadget is its own
bug (and overlaps `ssrf` URL-parsing), the **XSS / web-message / postMessage** gadget that leaks a token
is `xss`, the **id_token/access-token signature** attacks (alg:none, key confusion, jwk/jku) are `jwt`,
the forced cross-site authorization request is `csrf`, the OIDC server-side **URL fetch** is `ssrf`, and
the identity/privilege outcome overlaps `access-control`. Here they are the means or the payoff of an
OAuth takeover.

## 1. Recognize it

- **"Log in with <provider>"** or "Connect your <provider> account". The first request of the flow is
  always to the authorization endpoint: `GET /authorize?client_id=...&redirect_uri=...&response_type=
  code|token&scope=...&state=...` (sometimes `nonce`, `code_challenge`, `response_mode`).
- **`response_type`** tells the flow: `code` = authorization-code (code via browser, exchanged server-to-
  server), `token` = implicit (access token straight back in the URL fragment).
- **Recon the provider**: from the authorization hostname, GET `/.well-known/oauth-authorization-server`
  and `/.well-known/openid-configuration` for the endpoints and OPTIONAL features (registration_endpoint,
  request_uri support, webfinger, supported response_modes) - the hidden attack surface.
- **Tells of a bug**: no `state` parameter; a `redirect_uri` you can append to or traverse; implicit flow
  (`response_type=token`); a client that POSTs the identity/token to its own backend to make a session;
  an access token visible in the browser; an OIDC server that accepts URL-valued registration params.

## 2. Where it hides

Any SSO login, account-linking ("connect"), and third-party integration flow. High-value: clients using
the **implicit flow** (token in the browser) or doing a trust-the-POST session bootstrap; apps with an
on-site **open redirect** on a whitelisted domain; multi-IdP apps (mix-up); SaaS that returns the
provider **access token** to the client; and OAuth/OIDC authorization **servers** themselves (dynamic
client registration, request_uri, webfinger). The crown-jewel outcome is always account takeover on the
client, and for implicit tokens also direct API calls to the provider's resource server.

## 3. Test methodology

1. **Map the flow.** Capture the `/authorize` request and `/callback`; note client_id, redirect_uri,
   response_type, response_mode, scope, state, nonce, PKCE. Recon the `/.well-known/*` configs.
2. **Attack redirect_uri.** Append paths/queries/fragments; traverse (`/oauth/callback/../../path`);
   try subdomains, suffixes, `%2f`, `localhost.evil.net`, duplicate `redirect_uri`, discrepancy strings,
   and switch `response_mode` (query<->fragment/web_message) to change parsing. Goal: send the code/token
   to a page you control, or to an on-site open redirect / proxy page / XSS that leaks it.
3. **Attack state / CSRF.** Remove or reuse `state`. If accepted, build a forced-linking or login-CSRF
   PoC (initiate the flow with the attacker identity, deliver the completing request to the victim).
4. **Attack trust.** Submit an access token minted for a different (attacker) app to the client's login
   endpoint (audience not checked -> token substitution). Register the victim's unverified email at the
   provider (email-match ATO). Upgrade scope on the code exchange or /userinfo. Look for the access token
   exposed to the browser (then XSS/session -> provider pivot).
5. **Attack the flow mechanics.** PKCE downgrade (omit code_challenge; or plain method); replay an
   everlasting/not-client-bound code; provider mix-up across IdPs.
6. **Attack the OIDC server.** Dynamic client registration with `logo_uri`/`jwks_uri`/`request_uri`/
   `sector_identifier_uri` pointing at internal hosts (SSRF); webfinger enumeration/injection; redirect_uri
   session poisoning via autobinding. id_token signature attacks -> `jwt`.
7. **Prove impact**: log in as the victim, read their resource-server data with a stolen token, or show
   the SSRF/enumeration; not just a reflected value.

## 4. Known techniques (summary)

**Steal the code/token:** redirect_uri bypasses (append, traversal, subdomain/suffix, localhost, dup
param, response_mode switch), open-redirect + proxy-page + Referer/web-message/XSS leakage, implicit-flow
fragment leakage, account hijacking via redirect_uri (steal code, replay to /callback). Detail in
`references/redirect-uri-and-token-theft.md`.

**Forge/replay:** missing/weak/reusable state -> CSRF, forced OAuth profile linking, login CSRF; pre-auth
account linking and unverified-email match. Detail in `references/state-csrf-and-account-linking.md`.

**Unverified trust + mechanics + OIDC server:** access-token audience not validated / token substitution
(Salt "Oh-Auth"), access token exposed to browser -> provider pivot (TruffleSecurity), scope upgrade,
PKCE downgrade/plain, token-binding gaps (everlasting code, not-client-bound, no DPoP/mTLS), provider
mix-up, JWT id_token/access-token attacks (-> jwt), and OIDC server-side SSRF via dynamic registration /
request_uri / webfinger. Detail in `references/token-validation-scope-and-oidc.md`.

**Impact:** full account takeover (client and sometimes provider), token/code theft, resource-server data
access, privilege/scope escalation, SSRF/enumeration on the authorization server.

## 5. Common false positives

- **redirect_uri change accepted but the flow still fails safely.** The server echoes/accepts a tweaked
  redirect_uri but the code exchange re-checks the exact URI (server-to-server), so no token reaches you.
  Confirm you actually receive the code/token at your endpoint.
- **Missing state with OAuth-only login.** No state is weaker, but if the site logs in exclusively via
  OAuth (no password accounts to link), the impact is login-CSRF (into the attacker's account), not victim
  ATO; rate the real impact.
- **Implicit token you can read is your own.** Reading your own token in the fragment is expected; the
  finding is leaking the VICTIM's token off-site or an audience/trust gap, not the token's presence.
- **Scope string changes but access does not.** You added a scope but the provider still refuses the data;
  confirm the upgraded scope actually returns more.
- **Token exposed to the browser on a native/SPA by design.** Public clients legitimately handle tokens
  client-side; the finding is a web app leaking a server-side integration token, or an XSS-reachable
  provider token - show the pivot.
- **Open redirect with no OAuth impact.** An on-site open redirect alone is a separate, lower bug; it
  becomes OAuth-critical only when it forwards a code/token.
- **State present and validated.** If the server rejects a swapped state, CSRF is mitigated; not a finding.

## 6. Reporting

Lead with the **move** (redirect_uri token/code theft, open-redirect/proxy-page leak, implicit auth
bypass, state CSRF / forced linking, token-audience substitution, exposed token -> pivot, scope upgrade,
PKCE downgrade, OIDC SSRF) and the **impact** (logged in as the victim, read their resource-server data /
API key, linked the attacker identity, reached an internal host). Show the full `/authorize` request with
the tampered parameter, the `/callback` or exploit-server capture of the code/token, and the final proof
(victim data, admin action, or the account now controlled). For token substitution, show a token minted
for a different client accepted by the target. For forced linking, show the attacker's social account now
logging into the victim's account. State severity as account takeover / token theft / SSRF, not "OAuth
misconfiguration". Give the fix: exact-match `redirect_uri` allowlisting (no append/traversal/subdomain);
mandatory, unguessable, server-validated `state`; PKCE S256 for public clients; validate the access/id
token's **audience, issuer, nonce and client binding**; validate scope against the original grant; never
return provider tokens to the browser; verify provider emails and do not auto-link on email match; and
lock down OIDC dynamic registration / request_uri / webfinger (allowlist URL-valued params). Detail in
`references/methodology-and-reporting.md`.

## 7. Sources

See `sources.md` for the full list (8 sources, 8 extracted notes) with links.
