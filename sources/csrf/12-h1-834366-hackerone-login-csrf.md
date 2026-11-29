# HackerOne #834366 - Login CSRF on hackerone.com
Source: https://hackerone.com/reports/834366
Reporter: what_web (jaeHak) | Analysis by Jobert Abma | Disclosed 2020-06-12 | Severity Low (3.8) | Bounty $500
Scraped: 2026-11-29 (from search excerpt; full thread captured in Find step)

## Bug
A **login CSRF** on hackerone.com: an attacker could bypass the authenticity (CSRF) token during
LOGIN, forcing a victim's browser to log into an ATTACKER-controlled account. Root cause was in the
Devise (Rails auth) layer: parameter authentication was enabled in a way that let the login POST
proceed without a valid session-bound authenticity token, and an `authenticity_token` supplied as an
ARRAY (e.g. `authenticity_token[]=...`) bypassed the token comparison.

## Impact
Limited to login CSRF (not a general authenticity-token bypass for other actions, per HackerOne's
analysis): the victim is silently logged into the attacker's account. On its own low severity, but
login CSRF is the setup half of dangerous chains (see YesWeHack: login-CSRF + authenticated stored
XSS; or capturing the victim's subsequent activity/data entered into the attacker's account).

## Fix (from the disclosed patch)
HackerOne disabled Devise's `allow_params_authentication!` for the sessions controller and added a
guard that raises a SecurityError if that unsafe method is used (it "may introduce login CSRF
vulnerabilities when current_user is called after this method is invoked"), reset the session on
authentication, and added a regression test that a login POST with
`authenticity_token: ['this-is-an-array']` is rejected.

## Pattern / lesson
- **Login forms need CSRF protection too** (a pre-session token), not just post-login actions.
- **Token-as-array type confusion**: sending `token[]=x` can make a naive string comparison pass
  (array vs string) - test anti-CSRF tokens with array/type variations, not only absent/blank/random.
- Framework "parameter authentication" conveniences can silently re-open login CSRF.
```
