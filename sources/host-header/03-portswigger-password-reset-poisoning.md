# Password reset poisoning | PortSwigger

Source URL: https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning
Scraped: 2026-12-24

---

Password reset poisoning: an attacker makes a vulnerable site generate a password-reset link pointing to a domain THEY control, stealing the reset token to take over arbitrary accounts. First documented 2013 by James Kettle.

## How a reset works
1. User submits their username/email. 2. Site verifies the user and generates a unique high-entropy token tied to the account. 3. Site emails a link with the token as a query param: https://site.com/reset?token=.... 4. User visits the URL; site validates the token, maps it to the account, lets them set a new password, then destroys the token. Security relies on only the intended user seeing the token.

## The attack
If the reset URL is built from controllable input (the Host header):
1. Attacker submits a reset request for the VICTIM, intercepts the HTTP request, and sets Host: evil-user.net (or injects X-Forwarded-Host).
2. The victim gets a genuine reset email from the site, with a valid token, but the link's domain is the attacker's: https://evil-user.net/reset?token=....
3. If the victim clicks it (or an antivirus/link scanner fetches it), the token is delivered to the attacker's server.
4. The attacker visits the REAL site's /reset with the stolen token, sets a new password, and logs in as the victim.
(Increase click likelihood with a fake breach-notification warm-up.)

Even without controlling the link domain, the Host header can sometimes inject HTML into sensitive emails; email clients don't run JS, but dangling-markup attacks can still exfiltrate the token.

## Labs
- APPRENTICE: Basic password reset poisoning (change Host to the exploit server; deliver, read the token from the exploit-server access log).
- PRACTITIONER: Password reset poisoning via middleware (X-Forwarded-Host when Host is validated).
- EXPERT: Password reset poisoning via dangling markup (inject markup into the email to leak the token without controlling the link).

## Lesson
Build reset links from a server-side configured domain, not the Host/X-Forwarded-Host header.
