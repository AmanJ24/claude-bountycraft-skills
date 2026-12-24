# Note: Password reset poisoning (PortSwigger)

- **Vuln type / sub-variant**: Password reset poisoning via Host / X-Forwarded-Host (and dangling-markup variant).
- **Target type**: "Forgot password" flows that email a reset link built from the Host header.
- **Recon signal**: Reset link domain mirrors the request Host; app reads Host/X-Forwarded-Host to build the absolute reset URL.
- **Root cause**: Reset-link domain is derived from controllable input (Host) instead of a server-side configured domain.
- **Exploitation steps**:
  1. Submit a reset for the VICTIM; intercept and set `Host: attacker.com` (or inject `X-Forwarded-Host: attacker.com` when Host is validated - the "via middleware" lab).
  2. Victim gets a genuine email with a valid token but the attacker's domain; if they click (or a link scanner fetches it), the token hits the attacker's server.
  3. Attacker uses the stolen token on the REAL site's /reset to set a new password -> ATO.
  - Dangling-markup variant (EXPERT): can't control the link domain, so inject markup into the email to exfiltrate the token without a click.
- **Bypasses**: X-Forwarded-Host when Host is locked; dangling markup when the link is fixed.
- **Impact**: Full account takeover of arbitrary users.
- **Bounty**: Commonly high (ATO); specific amounts not stated here.
- **Labs**: Basic (APPRENTICE), via middleware/X-Forwarded-Host (PRACTITIONER), via dangling markup (EXPERT).
- **Lesson**: Build security-sensitive URLs from a configured domain, never the Host/X-Forwarded-Host.
- **Source**: Password reset poisoning, PortSwigger, https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning, 2026-12-24.
