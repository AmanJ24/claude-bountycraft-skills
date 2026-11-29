# YesWeHack - The ultimate Bug Bounty guide to exploiting CSRF vulnerabilities
Source: https://www.yeswehack.com/learn-bug-bounty/ultimate-guide-csrf-vulnerabilities
Author: Brumens (YesWeHack) | Published 2025-09-12
Scraped: 2026-11-29

## Core idea
CSRF exploits the trust a site places in a user's authenticated session (the session cookie the
browser auto-sends on every request). A site lacking robust CSRF protection lets an attacker force
state-changing actions: change email/password, make purchases, transfer funds - up to full ATO,
and full system compromise if the victim is a high-priv admin/dev.

## Attack steps
recon vulnerable app -> craft malicious request tailored to the feature -> deliver via page/email/
injected content -> victim triggers it (usually by visiting a malicious site) -> browser auto-adds
valid session cookie -> server processes forged request as legitimate.

## POST-based CSRF
Attacker hosts an HTML form that auto-submits a POST (JS `document.forms[0].submit()`). Harder than
GET (needs a hidden auto-submit form) but higher impact (state changes are usually POST).
Example - CMS role-change that ACCEPTS AN EMPTY CSRF TOKEN:
```
POST /admin/users/role HTTP/2
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=guest&role=admin&csrf=
```
PoC form sets `csrf=""` and still works -> guest becomes admin. Note `history.pushState('','','/')`
to hide the attacker URL.

## GET-based CSRF
Easier: victim only has to make a request (visit a URL / load an image). No CSRF token:
`<img src="http://example.com/account/settings?newEmail=attacker@example.com">` silently updates the
victim's email.

## Stored CSRF (in user-generated content)
If the app allows user HTML (rich-text editor) or has HTML injection, a stored `<img src=...>`
pointing at a GET CSRF endpoint fires for every viewer. Example: blog comments allow images, and
account-delete is a GET that "appears" to use a CSRF token - but the token is NOT tied to the user
session, so the SAME token works for all users -> persistent CSRF.

## CSRF in login forms + XSS chain
Login CSRF usually needs chaining to matter. Common: chain **login CSRF** (force the victim to log
into the ATTACKER's account) with **authenticated stored XSS** in that account's settings. Victim
is forced to log into the compromised account, the stored XSS then runs in the victim's browser.

## Advanced bypasses
- **Referer-present-only check**: many impls only validate Referer WHEN PRESENT. Suppress it with
  `<meta name="referrer" content="never">` (or `no-referrer`).
- **Method-override middleware** (`_method`): Laravel/Symfony/Express support an HTTP override param,
  commonly `_method`. A dev may skip CSRF protection on a DELETE/PUT endpoint believing forms can't
  issue it. But an HTML POST form with `<input type="hidden" name="_method" value="DELETE">` emulates
  DELETE:
```
POST /users/delete  (body: username=admin&_method=DELETE)
```

## Prevention
Synchronizer Token Pattern (per-session unpredictable token embedded in each form, server-verified);
Double-Submit Cookies (random value in both a cookie and a hidden field, server checks they match);
SameSite (Strict = only same-site; Lax = also top-level GET navigations to the origin); require user
interaction (re-enter password / security question) for sensitive actions.
```
