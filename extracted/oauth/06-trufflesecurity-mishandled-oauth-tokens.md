# Extraction: TruffleSecurity - Mishandled OAuth Tokens Open Backdoors (REAL)

- Vuln type / sub-variant: OAuth access_token exposure to the browser (token meant for server-to-server returned to the client), turning into mass account takeover of the UPSTREAM provider (GitHub/Azure/Slack/Heroku/Twitter) when chained with XSS or session hijack.
- Target type: SaaS platforms with "Connect to GitHub" style OAuth integrations; 75+ vendors analyzed, >10% mishandled GitHub tokens.
- Recon signal: After connecting an integration, look for the provider access_token in client-visible places: a token endpoint (e.g. GET /api/provider/github/provider-token), callback-page JS, JSON responses, localStorage. For web apps the token should never reach the browser.
- Root cause: The SaaS returns the user's provider access_token in plaintext to the client, instead of keeping it encrypted server-side for server-to-server API calls only.
- Exploitation steps:
  1. Find the endpoint/response that returns the provider access_token to the client (case study: a 30M+ user dev platform returned it via GET /provider-token).
  2. Chain with XSS: injected JS queries the token endpoint and exfiltrates the token -> with site-wide XSS, harvest tokens for all users.
  3. Or hijack a session, request the token, and pivot into the victim's GitHub/Azure/Slack account.
  4. Or (if the company folds) buy the domain and serve token-stealing JS.
- Bypasses used: chaining token exposure with XSS or session hijack; token use evades the provider's new-IP anomaly alerts (SaaS IPs change).
- Impact: mass theft of upstream-provider tokens -> pivot into corporate GitHub/Azure/Slack at scale. Real: Mintlify breach (~100 customer GitHub tokens stolen and used to pivot).
- Bounty: disclosure research (70% fixed, 20% ignored, 10% disputed).
- One-line lesson: an OAuth access_token for a backend integration must stay server-side; if it reaches the browser it is a finding, and XSS turns one exposed token endpoint into mass takeover of the integrated provider. Also weigh the granted SCOPES (email-only vs full repo).
- Prevention: never send provider access tokens to the client; encrypt/store server-side; gate sensitive token retrieval behind MFA; minimize scopes.
- Source: TruffleSecurity (Joe Leon), Mishandled OAuth Tokens Open Backdoors. https://trufflesecurity.com/blog/mishandled-oauth-tokens-open-backdoors
