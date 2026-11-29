# CSRF - normalized tags across extracted notes

## Sub-variant tags
- `no-defense-csrf` - no token at all (01, 02, 09)
- `token-missing-or-empty-accepted` - present-only check / empty token works (02, 06, 03)
- `token-not-session-bound` - reuse any valid token (02, 03, 06)
- `token-predictable-or-leaked` - guessable / leaked via Referer / in API response (06, 11)
- `token-type-confusion` - array/`token[]` defeats compare (12)
- `double-submit-weak` - naive unsigned double-submit, cookie-injection (07)
- `method-based-csrf` - PUT/PATCH downgrade, `_method` override (02, 03, 05, 06)
- `method-verb-confusion` - GET/HEAD skips the token check (08, 13)
- `content-type-csrf` - form-urlencoded / text/plain JSON smuggle / simple request (03, 05, 06, 10)
- `samesite-lax-get` - state-changing GET under Lax (05, 06)
- `samesite-2min-window` - fresh default-Lax cookie + cross-site POST (05, 06)
- `samesite-strict-client-redirect` - on-site redirect gadget makes it same-site (01)
- `samesite-sibling-domain` - same-site != same-origin; subdomain foothold (05)
- `referer-bypass` - suppress (`no-referrer`) / substring / present-only (02, 03, 06)
- `graphql-csrf` - content-type + method confusion on /graphql (04, 08, 13)
- `xs-search` - GET-CSRF GraphQL as a timing oracle (04)
- `stored-csrf` - `<img>` in user content fires for every viewer (02)
- `login-csrf` - force victim into attacker session (02, 12)
- `oauth-state-csrf` - missing `state` -> login/authorize CSRF (11) [cross-ref access-control/cors]
- `client-side-csrf` - postMessage/DOM builds request with real token (07, 11) [cross-ref xss]
- `multi-step-csrf` / `clickjacking-assisted` (06)

## Target-surface tags
`change-email` `change-password` `disable-2fa` `role-change` `delete-account` `fund-transfer`
`profile-update` `signup-email-api` `graphql-mutation` `login-form` `admin-action`

## Impact tags
`account-takeover` (09, 10, 13 chainable) `privilege-escalation` `data-change` `login-hijack`
`info-disclosure` `xs-search-enumeration`

## Delivery / PoC tags
`auto-submit-form` `img-tag-get` `meta-refresh` `iframe` `xhr-withCredentials` `fetch-credentials-include`
`history.pushState` `meta-referrer-no-referrer` `exploit-server`

## Defense tags (for prevention/reporting)
`synchronizer-token` `signed-double-submit` `fetch-metadata-sec-fetch-site` `custom-header-required`
`origin-referer-verify` `__Host-prefix` `samesite-defense-in-depth` `user-interaction-reauth`
`session-bound-token` `pre-session-login-token`

## Real-world anchors
- DoD #410099 change-email->ATO; Khan Academy #419891 signup-email CSRF->ATO (High); GitLab #1122408
  GraphQL GET CSRF ($3,370); HackerOne #834366 login CSRF ($500); Grafana CVE-2022-21703 (SameSite-Lax
  + text/plain;application/json); GitHub 2019 HEAD-as-POST OAuth bypass.

## Cross-skill pointers
- `cors` (SameSite/same-site trust, reflected-origin credentialed fetch, JSON CSRF via CORS misconfig)
- `xss` (XSS reads the CSRF token outright, defeating it; login-CSRF + stored XSS chain)
- `access-control` (the state-changing action's server-side authz; OAuth redirect_uri/state)
- `business-logic` (CSRF + race condition chains)
