# Extraction: DecryptionDigest - OAuth 2.0 Security Misconfigurations

- Vuln type / sub-variant: Four core misconfigurations framed defensively (each inverts to a test): (1) open/loosely-validated redirect_uri, (2) missing/weak state (CSRF), (3) public clients without PKCE, (4) insufficient scope validation + insecure token storage. Plus consent-phishing.
- Target type: OAuth 2.0 deployments, especially public clients (SPAs, mobile).
- Recon signal: redirect_uri validation style, presence of state, whether PKCE is required for public clients, scope enforcement, where tokens are stored.
- Root cause: optional-by-spec security controls omitted or implemented loosely.
- Exploitation-relevant content (inverted controls = tests):
  - Flaw 1 redirect_uri: loose validation lets the code/token go to an attacker (same bypasses as other sources: traversal, subdomain, open-redirect chain).
  - Flaw 2 state: missing/weak state -> CSRF / forced linking / login CSRF.
  - Flaw 3 PKCE: public clients without PKCE are open to authorization-code interception; PKCE (S256) binds the code to the client that started the flow.
  - Flaw 4 scope + storage: scope not validated -> privilege escalation; tokens in localStorage/URL -> theft; consent phishing tricks users into approving a malicious client.
- Bypasses used: redirect_uri parsing bypasses; absence of PKCE; absence of state.
- Impact: ATO, CSRF, code interception, privilege escalation, token theft.
- Bounty: n/a (reference, includes a 2025-2026 CVE reference card).
- One-line lesson: the four must-haves are exact redirect_uri match, mandatory validated state, PKCE for public clients, and validated scope + safe token storage; the absence of any one is the finding. Consent phishing is the social-engineering variant.
- Prevention: implement all four controls; PKCE S256; short-lived tokens stored securely; review consent screens.
- Source: DecryptionDigest, OAuth 2.0 Security Misconfigurations. https://www.decryptiondigest.com/blog/oauth2-security-common-misconfigurations
