# Extract: H1 #1122408 - GitLab GraphQL GET CSRF (X-CSRF-Token bypass)

- **Vuln type / sub-variant:** HTTP method-confusion CSRF on GraphQL (GET bypasses the POST-only token check).
- **Target type:** `/api/graphql` mutations protected by an `X-CSRF-Token` header on POST.
- **Recon signal:** A mutation requires `X-CSRF-Token` on POST but the same mutation works over GET with no token.
- **Root cause:** CSRF check only applied to POST; GET requests were not expected to carry (or be checked for) the token, so the protection was skipped.
- **Exploitation steps:** build an auto-submitting HTML `<form method="GET" action="/api/graphql/">` with `query` and `variables` inputs for a mutation (e.g. `createSnippet`); add `<meta name="referrer" content="no-referrer">`; victim opens the page while logged in -> mutation executes on their account.
- **Bypasses used:** GET instead of POST (form natively issues GET); any mutation is reachable this way (system-wide).
- **Impact:** Arbitrary authenticated GraphQL mutations on the victim (High 7~8.9).
- **Bounty:** $3,370; fixed in GitLab 14.0.2. (Regression: introduced ~1 month before report.)
- **One-line lesson:** Retry every token-protected POST as GET (and HEAD) - if the CSRF filter is method-scoped, GET skips it entirely; on GraphQL this exposes every mutation at once.
- **Source:** HackerOne #1122408 (az3z3l / GitLab). https://hackerone.com/reports/1122408
