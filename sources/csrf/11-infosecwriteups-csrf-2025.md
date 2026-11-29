# InfoSec Write-ups - CSRF in 2025: "Solved" But Still Bypassable (partial - member-only)
Source: https://infosecwriteups.com/csrf-in-2025-solved-but-still-bypassable-942ca382ab77
Author: Vivek PS | 2025-02-28 | NOTE: Medium member-only; only the free intro below is captured
(no paywall bypass). Used for the modern-failure-mode taxonomy only.
Scraped: 2026-11-29

## Thesis
"We use SameSite cookies / CSRF tokens in place" is not a guarantee. In 2025 CSRF survives not as
the old "force a logged-in user to change their email" but via modern web APIs, misconfigured OAuth,
and CORS mistakes that make apps THINK they're safe. Bug hunting is about misconfigurations, edge
cases, and forgotten endpoints, not perfect implementations.

## Five modern failure modes (where CSRF protections fail in 2025)
1. **SameSite=None without proper CORS rules** -> cross-origin credentialed requests still work.
2. **CSRF tokens leaked in API responses** -> attacker reads the token, then forges the request.
3. **OAuth flows that don't verify the `state` parameter** -> login/authorization CSRF, tricking
   users into granting unintended permissions (OAuth login hijack via CSRF).
4. **postMessage APIs blindly accepting cross-origin messages** -> attacker uses an iframe to inject
   requests (client-side CSRF).
5. **Mobile apps with weak CSRF protection** -> many don't properly check CSRF tokens.

## Lesson for the hunter
It's never about whether a protection exists; it's about how it's actually implemented. Modern CSRF
lives at the seams: SameSite+CORS interaction, token leakage, OAuth state, postMessage, mobile.
(Deeper content is behind the paywall and not reproduced; OAuth-state and postMessage CSRF are
cross-referenced to the cors/access-control skills.)
```
