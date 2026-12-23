# GraphQL API vulnerabilities - source candidates and scrape resolution

Queue 2, Tier 1, skill 2/5. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (9 source files, covering 15-20+ distinct techniques/CVEs)
- 01 PortSwigger Academy GraphQL topic (methodology + 5-lab ladder) - https://portswigger.net/web-security/graphql
- 02 YesWeHack hacking GraphQL endpoints (introspection, suggestion-fuzz, query IDOR, mutation mass-assignment, batching) - https://www.yeswehack.com/learn-bug-bounty/hacking-graphql-endpoints
- 03 HackTricks GraphQL API security testing (full catalogue, endpoint discovery, introspection bypass, batching, injection) - https://hacktricks.wiki/en/pentesting-web/graphql.html
- 04 OWASP GraphQL Cheat Sheet (attack surface + defenses: depth/amount limiting, cost analysis, introspection off) - https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
- 05 awes0meness PortSwigger GraphQL ALL-LABS walkthrough (exact solutions to all 5 labs; eval map) - https://medium.com/@awes0me.writes/portswigger-labs-graphql-api-vulnerabilities-writeup-all-labs-a47f1a7d12cf (isAccessibleForFree)
- 06 chs.us GraphQL security guide (introspection to authz; encyclopedic + CVEs) - https://chs.us/guides/graphql/
- 07 Vaadata GraphQL vulnerabilities, common attacks, security tips - https://www.vaadata.com/en/blog/graphql-api-vulnerabilities-common-attacks-and-security-tips/
- 08 WunderGraph 13 most common GraphQL vulnerabilities (DoS, aliasing, batching, injection, prod-readiness) - https://wundergraph.com/blog/the_complete_graphql_security_guide...
- 09 Detectify / Jon Bottarini REAL: New Relic parameter-smuggling field-level authz bypass (licenseKey exfil) - https://detectify.com/blog/graphql-abuse-bypass-account-level-permissions-through-parameter-smuggling

## Distinct techniques covered across the 9
Endpoint discovery (/graphql, /api, /v1/graphql, graphiql; JS-file keyword hunt; {__typename} confirm), introspection (full query + Voyager/InQL), introspection-disabled bypass via field-suggestions fuzzing (Clairvoyance/GraphQLmap), introspection-defense bypass via newline/obfuscation after __schema, private-field exposure (postPassword/credentials), access-control + IDOR via resolver (change internalId/id), field-level authz bypass / PARAMETER SMUGGLING (add a sensitive field to a reachable object), mutation mass-assignment (inject role:Admin), alias-based batching brute-force (bypass per-request rate limits), batching to bypass auth/rate-limit, GraphQL CSRF (x-www-form-urlencoded / GET, no token), injection pass-through (SQLi/NoSQLi/OS via resolver args), DoS (deep/nested/circular queries, aliasing amplification, field duplication, directive overloading), information disclosure via verbose errors, deprecated/hidden fields. Real: New Relic licenseKey smuggling.

## Not used
- medium.com/@jpablo13 "Definitive Guide" and infosecwriteups xalgord "Critical IDOR $12,500" are Medium MEMBER-ONLY (isAccessibleForFree:false) -> PAYWALLED, skipped per project rule. The xalgord TL;DR (introspection publicly enabled + batch query + IDOR -> read/modify other users' financial transactions, CVSS 9.1, $12,500 fintech) is noted here from the free preview as a real-world data point only; its body was not scraped/used.
- osintteam.blog playbook, invadel, imperva, afine, venedy, wundergraph-adjacent, aw-junaid cheatsheet, scribd: coverage saturated by 01-09.

## Paywalled / skipped (listed)
- https://medium.com/@jpablo13/the-definitive-guide-to-graphql-for-bug-bounty-... (member-only)
- https://infosecwriteups.com/graphql-security-how-i-found-and-exploited-critical-idor-...-42ab78e13642 (member-only)
