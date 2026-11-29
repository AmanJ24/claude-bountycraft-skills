# Extract: Checkmarx - GraphQL CSRF via method/verb confusion

- **Vuln type / sub-variant:** HTTP method/verb confusion CSRF; content-type misconfiguration on GraphQL.
- **Target type:** GraphQL APIs that CSRF-protect only POST+`application/json`.
- **Recon signal:** A mutation protected by `X-CSRF-Token` on POST but accepted over GET/HEAD; server parses non-JSON content types.
- **Root cause:** CSRF check scoped to one method/content-type; other methods (GET/HEAD) or formats skip the check.
- **Exploitation steps:** replay the protected POST mutation as GET (query/variables in query string) or HEAD; or as form-urlencoded/text-plain POST; auto-submit form delivers it.
- **Bypasses used:** GET-instead-of-POST (GitLab #1122408: GET skips X-CSRF-Token); HEAD-handled-as-POST (GitHub 2019 OAuth bypass); non-JSON content type.
- **Impact:** Any authenticated mutation (system-wide on GraphQL); OAuth control bypass (GitHub).
- **Bounty:** n/a (references GitLab $3,370 report, GitHub finding).
- **One-line lesson:** If a state-changing op is also accepted over a method/content-type the CSRF filter doesn't guard (GET/HEAD, urlencoded/text-plain), the token check is simply skipped - always retry a protected POST as GET and HEAD.
- **Source:** Checkmarx - What's Old Becomes New Again: CSRF Attacks on GraphQL APIs. https://checkmarx.com/blog/whats-old-becomes-new-again-csrf-attacks-on-graphql-apis/
