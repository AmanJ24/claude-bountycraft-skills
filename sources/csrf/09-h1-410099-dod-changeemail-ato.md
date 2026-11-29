# HackerOne #410099 - DoD: Account takeover via CSRF in "Account details"
Source: https://hackerone.com/reports/410099
Reporter: mik317 (Michele Romano) | Disclosed 2019-01-11 | Severity Medium
Scraped: 2026-11-29

## Bug
A DoD ShopCart web app's "Account details" (profile update) endpoint is a POST with NO anti-CSRF
protection (no token, no CAPTCHA). An attacker-hosted CSRF form changes the victim's account data,
including the EMAIL ADDRESS.

## Exploitation -> account takeover
1. Victim (logged in) opens the attacker's CSRF file -> the victim's account email (and username)
   is silently changed to the attacker's email.
2. Attacker (anonymous, no account access) goes to login -> "Forgot password" -> enters the email
   now set on the victim's account (the attacker's email) -> receives a password-reset link ->
   resets the password -> full ATO.

## Pattern / lesson
The canonical CSRF->ATO chain: an unprotected profile-update (change-email) endpoint is enough for
full takeover because changing the email pivots directly into the password-reset flow. "Change email"
is the single most impactful CSRF target. Fix: anti-CSRF token + CAPTCHA / re-auth on account-detail
changes; require the current password or email-confirmation before an email change takes effect.
```
