# Recognizing CSRF and its attack surfaces

## The three conditions (all must hold)
1. **A worthwhile state-changing action.** It mutates server state on the victim's behalf. Public/
   read-only/self-only-no-impact actions usually don't count.
2. **Authentication by an auto-sent credential only.** The browser attaches it with no scripting:
   a **session cookie** (the common case), **HTTP Basic**, or a **TLS client certificate**. If auth
   is a bearer token / JWT in an `Authorization` or custom header, the browser does NOT auto-send it
   -> not CSRF-able. Quick test: strip the `Authorization`/custom headers from the request and replay
   with only cookies - if it still works, it's cookie-authenticated.
3. **No unpredictable parameter.** The request contains nothing the attacker can't guess or
   reproduce: no current-password field, no server-issued one-time value the attacker can't read, no
   session-bound CSRF token (unless that token is bypassable - see token-validation-bypasses).

Corollary (Intigriti): the session cookie must also be sent cross-site, i.e. `SameSite=None` or
`Lax` (and for Lax, you need a GET/override/window/subdomain path). `SameSite=Strict` with no bypass
path blocks the send.

## High-value target surfaces (ranked by impact)
- **Change email / add email / change recovery address** - pivots into password reset -> ATO. The
  single best CSRF target (DoD #410099, Khan Academy #419891).
- **Change/reset password**, **disable 2FA**, **add a security key / recovery method**.
- **Change role / permissions / team membership** - privilege escalation (guest -> admin).
- **Transfer money, points, credits; place/cancel orders; change payout details.**
- **Link/unlink social accounts, OAuth authorization/consent** (cross-ref access-control for `state`).
- **Add API key / webhook / mail-forward rule** - persistence.
- **Delete account / resources.**
- **Login / logout** - login CSRF (force victim into attacker session), logout CSRF (chain enabler).

## Where to look
- Account settings, security settings, billing, team/org admin, API-key management, integrations.
- Any endpoint that moved from a classic HTML form to a **JSON API** or a new **HTTP method** on the
  belief that made it CSRF-safe (it often didn't).
- **GraphQL** endpoints and exposed **GraphiQL**.
- **User-generated content** that renders HTML or embeds images (stored CSRF via `<img>`).
- Routes honoring **`_method` / `X-HTTP-Method-Override`**.

## Fast triage of a captured request
1. Does it change state and matter? (if no -> likely informative)
2. Remove `Authorization`/custom headers, keep cookies - still works? (yes -> cookie-auth)
3. Is there a token/unpredictable value? (no -> likely vulnerable; yes -> go to token-validation-bypasses)
4. What is `Set-Cookie ... SameSite`? (None/Lax -> cross-site send feasible; Strict -> need a bypass path)
5. What method/content-type? (note for method-confusion and content-type tests)

## Recon signals in responses/headers
- `Set-Cookie: session=...; SameSite=Lax` (or missing SameSite = default Lax) or `SameSite=None`.
- No `csrf`/`authenticity_token`/`__RequestVerificationToken` in the state-changing request.
- A token that is identical across sessions/users (not session-bound) or appears in a URL/response
  body (leakable).
- The app accepts multiple content types or methods for the same endpoint.
