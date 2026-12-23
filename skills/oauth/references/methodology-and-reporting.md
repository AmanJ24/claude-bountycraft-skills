# OAuth/OIDC methodology and reporting

## End-to-end methodology
1. **Recognize + recon**: find the SSO/link flow; capture `/authorize` and `/callback`; note client_id,
   redirect_uri, response_type, response_mode, scope, state, nonce, PKCE; GET
   `/.well-known/oauth-authorization-server` and `/.well-known/openid-configuration`.
2. **redirect_uri / token theft**: append, traverse, subdomain/suffix, localhost, dup-param, discrepancy,
   response_mode switch; reach an on-site open redirect / proxy page / XSS; steal the code (replay to
   /callback) or the implicit token (fragment exfil). (`redirect-uri-and-token-theft.md`)
3. **state / CSRF**: remove/reuse state -> forced linking (victim ATO) or login CSRF; implicit-flow auth
   bypass by tampering the identity POST; pre-auth linking / unverified-email ATO.
   (`state-csrf-and-account-linking.md`)
4. **trust / mechanics / OIDC server**: token audience not validated (token substitution), exposed token
   -> provider pivot, scope upgrade, PKCE downgrade, token-binding gaps, mix-up, JWT id_token attacks,
   OIDC dynamic-registration/request_uri/webfinger SSRF/enum. (`token-validation-scope-and-oidc.md`)
5. **Prove impact**: log in as the victim, read their resource-server data/API key, link the attacker
   identity, or demonstrate the SSRF.

## Driveability notes (for labs / self-eval)
- The implicit-flow AUTH BYPASS lab is driveable with no victim: intercept and tamper your own identity
  POST.
- redirect_uri hijack, open-redirect token theft, proxy-page, and forced-linking labs need the exploit
  server AND a victim bot to visit the delivered exploit. If the victim bot is not dispatching (observed:
  zero victim hits in the exploit-server access log), these cannot be driven to the green banner even
  though the chain is correct - document it as a victim-delivery limitation, not a methodology gap.
- OIDC dynamic-registration SSRF needs a reachable internal/OAST target (Collaborator-class), so it is
  OAST-limited in the same way as blind SSRF labs.

## Reporting checklist
1. **Move + flow**: name it (redirect_uri code/token theft, open-redirect/proxy leak, implicit auth
   bypass, state CSRF / forced linking, token-audience substitution, exposed-token pivot, scope upgrade,
   PKCE downgrade, OIDC SSRF) and which flow (code / implicit / OIDC).
2. **Evidence**: the `/authorize` request with the tampered parameter; the capture of the code/token (your
   endpoint / exploit-server log) OR the tampered identity POST; and the final proof (victim data, admin
   action, account controlled, internal host reached).
3. **For token substitution**: a token minted for a different client accepted by the target.
4. **For forced linking**: the attacker's social account now logging into the victim's account.
5. **Impact statement**: account takeover (client and/or provider), token/code theft, resource-server data
   exposure, privilege/scope escalation, or SSRF/enumeration. Not "OAuth misconfiguration".

## Fixes to recommend
- Exact-match `redirect_uri` allowlisting (no append/traversal/subdomain/localhost); require and match
  `redirect_uri` on the code exchange (server-to-server).
- Mandatory, unguessable, session-bound, server-validated `state`; `nonce` for OIDC.
- PKCE S256 for public clients; do not accept plain or allow downgrade.
- Validate the access/id token's `aud`, `iss`, `nonce`, `exp`, and client binding before trusting the
  identity; prefer code flow with server-side verification over bare access tokens.
- Validate `scope` against the original grant; enforce least privilege.
- Never return provider tokens to the browser; store them encrypted server-side; gate sensitive retrieval
  behind MFA.
- Verify provider emails; never auto-link accounts on email match alone.
- Lock down OIDC dynamic registration, `request_uri`, and webfinger; allowlist all URL-valued parameters
  (prevent SSRF); harden framework autobinding.
- Expire/rotate/bind authorization codes and refresh tokens; enforce DPoP/mTLS where applicable.
- Avoid the implicit flow; use authorization code + PKCE.
