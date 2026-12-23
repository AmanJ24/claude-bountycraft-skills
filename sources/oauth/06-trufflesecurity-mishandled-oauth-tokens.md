# Mishandled OAuth Tokens Open Backdoors (TruffleSecurity, REAL)

Source URL: https://trufflesecurity.com/blog/mishandled-oauth-tokens-open-backdoors
Author: Joe Leon (Truffle Security), 2024-12-19
Scraped: 2026-12-24

---

Real research: analyzed 75+ popular SaaS vendors with GitHub OAuth integrations and found more than 10% mishandled GitHub access_tokens. Attackers can pivot into corporate accounts on GitHub, Azure, Slack, Heroku, Twitter, etc. (This is not a GitHub vuln; it is how SaaS providers implement OAuth.)

## The flaw
Typical OAuth flow: user authenticates to GitHub (A,B); GitHub returns a code to the SaaS provider (C); the SaaS provider exchanges the code for an access_token server-to-server (D) and uses it for API calls. The token is only needed server-to-server; the user should never see it.

Atypical (vulnerable) flow: some SaaS providers return the user's access_token in PLAINTEXT to the browser. For web apps there is no valid reason to expose it client-side.

## Case study
A developer-experience platform with 30M+ users returned plaintext GitHub access_tokens via GET /api/provider/github/provider-token. The client could query it directly.

## Risk and chaining
Exposing a user's own token is low-risk alone, but chained with XSS it is critical: injected JS queries /api/provider/github/provider-token, reads the access_token, and exfiltrates it to the attacker. With XSS affecting all users, GitHub tokens can be harvested at scale (30M+ users). Also: if the company folds, an attacker could buy the domain, add token-stealing JS, and collect tokens. Or simply hijack a session, request the token, and pivot into GitHub.

## Why it matters
Compromising a SaaS platform that integrates with GitHub harvests GitHub access_tokens at scale; SaaS providers are softer targets than the giants they integrate with. Real-world: the Mintlify breach (2024) - a threat actor accessed ~100 customer GitHub access_tokens stored by Mintlify and pivoted into those GitHub accounts. Detection is hard: a stolen OAuth token used via the SaaS app's changing IPs often does not trigger the new-IP email alerts a password login would.

## Fix / defense
Do not send user access tokens in plaintext to the client; encrypt and store them server-side; only secure systems access them. GitHub's best practices: tokens encrypted and stored on the back end, accessed only by secure systems. Users should not retrieve sensitive tokens without passing MFA. Remediation disclosure result: 70% fixed, 20% ignored, 10% disputed.

## Generalizable lessons
- Hunt for OAuth access_tokens exposed to the browser (callback pages, token endpoints like /provider-token, JSON responses, localStorage). A token meant for server-to-server that reaches the client is a finding, and XSS turns it into mass ATO.
- Evaluate the SCOPES a SaaS provider requests (email-only vs full repo access) because a leaked broad-scope token is far worse.
- Token theft via a SaaS integration pivots into the upstream provider (GitHub/Azure/Slack) and evades the provider's anomaly detection.
