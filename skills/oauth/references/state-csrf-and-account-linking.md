# state CSRF, forced account linking, and account-takeover via identity

OAuth's `state` is the client's CSRF token for the flow. Its absence or weakness turns the whole login
into a CSRF, and a few identity-trust gaps give account takeover without stealing any token.

## state weaknesses
`state` should be unguessable and tied to the user's session, passed to the authorization server and
validated when the response returns. Test:
- **Missing**: no `state` at all -> no CSRF protection.
- **Not validated**: `state` is sent but the server never checks it -> submit `/callback?code=...&
  state=WRONG` and see if the code is still exchanged.
- **Predictable**: sequential/timestamp/static values.
- **Reusable**: the same `state` is accepted more than once.

## Forced OAuth profile linking (victim ATO)
Precondition: the app lets users log in by password AND link a social account via OAuth, and `state` is
missing/unvalidated.
1. As the attacker, start the "link a social account" flow with YOUR social identity; capture the linking
   request (the `/callback?code=ATTACKER_CODE`).
2. Do NOT complete it yourself. Deliver that completing request to the logged-in victim (CSRF: an auto-
   submitting form / image / top-level nav to the callback).
3. The victim's session completes the link, binding YOUR social identity to the VICTIM's app account.
4. You now log into the victim's account by "Log in with <provider>" using your own social account.
(PortSwigger PRACTITIONER "Forced OAuth profile linking". Needs the victim to be logged in and the victim-
delivery to work.)

## Login CSRF (attacker-account ATO)
If the site logs in exclusively via OAuth, missing `state` still lets you log the VICTIM into the
ATTACKER's account (so the victim's actions/data land in the attacker's account). Lower impact than victim
ATO but still a finding.

## Implicit-flow authentication bypass (no victim needed)
Many clients, after the implicit flow, POST the user data (id/email + access token) to their own backend
to create a session. The backend has no secret to compare, so it IMPLICITLY trusts the POST. Intercept
that POST and change the email/sub/user-id (and keep/any token) to impersonate any user. This is the
APPRENTICE lab and is driveable without a victim bot.

## Pre-authentication account linking / unverified email (victim ATO)
Clients assume the provider's stored data is correct. Two variants:
- **Unverified email at the provider**: register at the OAuth provider with the victim's email WITHOUT
  verifying it; when the client logs you in by email, you become the victim.
- **Pre-auth linking at the client**: register at the CLIENT with the victim's email (classic signup)
  before the victim does; when the victim later "Logs in with Google" (email matches), the client merges /
  links Google to the attacker-owned account -> attacker controls it.

## Why this matters
These give takeover with NO token theft: the weakness is trusting an identity the attacker can influence
(a forgeable flow completion, or an email the attacker can claim). Always test: is there a `state`? is the
post-flow identity POST validated against the token? does the client auto-link on email match? does the
provider verify emails?

## Fixes
Mandatory unguessable session-bound `state`, validated on return; bind the implicit-flow session POST to a
server-verified token (check audience + that the token identifies the claimed user); never auto-link
accounts on an unverified email; verify provider emails.
