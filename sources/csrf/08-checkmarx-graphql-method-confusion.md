# Checkmarx - What's Old Becomes New Again: CSRF Attacks on GraphQL APIs
Source: https://checkmarx.com/blog/whats-old-becomes-new-again-csrf-attacks-on-graphql-apis/
Author: Ines Martins | 2022-11-28
Scraped: 2026-11-29

## Core
GraphQL separates queries (read) from mutations (state change); mutations SHOULD be POST-only. But
GraphQL servers are still vulnerable to CSRF via (a) HTTP method/verb confusion and (b) content-type
misconfiguration.

## HTTP method/verb confusion (real)
- **GitHub (Nov 2019)**: faulty validation made HEAD requests handled as authenticated POST ->
  bypassed OAuth controls (teddykatz writeup).
- **GitLab (HackerOne #1122408)**: attacker bypassed GitLab's `X-CSRF-Token` header validation on
  specific GraphQL mutations by using GET requests. Quote (paraphrased): when a GET is sent, the
  backend does NOT expect the X-CSRF-Token header, so the existing CSRF protection is bypassed.
Lesson: if the server accepts a state-changing operation over a method/verb it does not CSRF-protect
(GET, HEAD), the token check is skipped.

## Content-type misconfiguration
By the GraphQL docs, servers should only accept POST with `application/json`. But middleware often
parses other formats (urlencoded, multipart, text/plain), and attackers send "unsupported" formats
that still parse -> no anti-CSRF -> CSRF. (Same well-known REST issue, worth checking in GraphQL.)

## Tooling
BatchQL (assetnote) - a GraphQL security auditing script that tests GET-based and POST-based CSRF.
Not foolproof; a good indicator to investigate further.

## Secure-by-default recommendations (what, when missing, is the bug)
- Only allow mutations over POST; only accept POST with `application/json`.
- Enforce/strongly encourage queries over POST too (devs sometimes implement state changes as
  queries).
- Surface the impact of CORS + cookie config; alert on `Access-Control-Allow-Origin: *` or
  `SameSite=None`.
- Support and default to strong anti-CSRF (anti-forgery tokens).
```
