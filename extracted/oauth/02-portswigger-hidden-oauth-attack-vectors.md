# Extraction: PortSwigger Research - Hidden OAuth attack vectors (Michael Stepankin)

- Vuln type / sub-variant: Lesser-known server-side OAuth/OIDC attack surface: SSRF by design via OpenID Dynamic Client Registration (logo_uri/jwks_uri/sector_identifier_uri/request_uri), redirect_uri session poisoning via framework autobinding, and the /.well-known/webfinger user-enumeration + injection endpoint.
- Target type: OAuth/OIDC authorization servers (MITREid Connect, ForgeRock OpenAM) and any OIDC provider implementing the optional spec features.
- Recon signal: Check /.well-known/openid-configuration for registration_endpoint, request_uri support, and webfinger. OIDC's optional features are the hidden surface.
- Root cause: OIDC specs define optional features (dynamic registration, request_uri, webfinger) that take attacker-controlled URLs and fetch them server-side, or reflect/bind attacker input, enabling SSRF/injection/poisoning.
- Exploitation steps:
  - Chapter 1 - Dynamic Client Registration SSRF: POST to the registration endpoint with logo_uri (or jwks_uri, sector_identifier_uri, request_uri) pointing at an internal host; the server fetches it -> SSRF. CVE-2021-26715 (MITREid Connect logo_uri SSRF). The server renders/fetches the URL during the consent/registration flow.
  - Chapter 2 - redirect_uri session poisoning: Spring autobinding (CVE-2021-27582) lets extra request params bind to server-side objects, poisoning the stored redirect_uri / session so a later step uses an attacker value.
  - Chapter 3 - webfinger: GET /.well-known/webfinger?resource=... enumerates all usernames (makes user names well-known); in ForgeRock OpenAM it was vulnerable to LDAP injection via the webfinger resource parameter.
- Bypasses used: using OIDC optional URL-valued parameters as SSRF vectors; framework autobinding to reach non-exposed fields.
- Impact: SSRF (internal network / cloud metadata reach), user enumeration, LDAP injection, session/redirect poisoning -> code/token theft.
- Bounty: n/a (research); CVE-2021-26715, CVE-2021-27582.
- One-line lesson: the OIDC authorization server itself has attack surface beyond the client - every URL-valued OIDC parameter (logo_uri/jwks_uri/request_uri/sector_identifier_uri) is a server-side fetch (SSRF), and webfinger/dynamic-registration add enumeration/injection/poisoning. Always read /.well-known/openid-configuration.
- Prevention: disable or lock down dynamic client registration; allowlist/validate all URL-valued params (no SSRF); restrict webfinger; harden autobinding.
- Source: PortSwigger Research, Hidden OAuth attack vectors (Michael Stepankin). https://portswigger.net/research/hidden-oauth-attack-vectors
