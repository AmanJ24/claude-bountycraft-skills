# Extracted: H1 #324005 Ping Identity SAML import SSRF
Source: 19-h1-pingidentity-saml-import-ssrf.md | https://hackerone.com/reports/324005

- Vuln type / sub-variant: SSRF via "import SAML metadata by URL" (adjacent to SAML-metadata-upload XXE; XML-import surface).
- Target type: PingOne Identity admin, Add SAML Application -> import metadata via URL (Java 1.8 server-side fetch) or upload.
- Recon signal: an "import via URL" option beside file upload; server-side fetch that "functions as intended" - use error-message differentials as a blind oracle.
- Root cause: server fetches user-supplied URI without SSRF controls; error messages leak connection success/failure.
- Exploitation steps: supply https://localhost (TLS cert error = reached), https://localhost:22 (connect fail), http://169.254.169.254/latest/meta-data/ (ajax redirect = reachable) vs .../a (connect fail); differential responses map internal hosts/ports; reached *.corp.pingidentity.com internal artifactory.
- Bypasses: n/a (blind oracle via error strings).
- Impact: blind SSRF to internal IPs/hosts + AWS metadata behind security groups; recon/escalation. Medium 6.1.
- Bounty: $450.
- Lesson: SSO/IdP "import SAML metadata" is a recurring XXE/SSRF surface - by-URL = SSRF, by-upload = classic/blind XXE (cf. Spring Security SAML XXE CVE-2023-34034/CVE-2024-22257); mine error-message differentials as a blind oracle when there's no reflection.
