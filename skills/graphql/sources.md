# GraphQL API vulnerabilities - sources

9 sources covering 15-20+ distinct techniques. Each has a structured note in `extracted/graphql/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, GraphQL API vulnerabilities (topic + 5-lab ladder). https://portswigger.net/web-security/graphql - note 01
2. YesWeHack (Alex Brumen), Hacking GraphQL endpoints with introspection, query, mutation, batching attacks. https://www.yeswehack.com/learn-bug-bounty/hacking-graphql-endpoints - note 02
3. HackTricks, GraphQL API Security Testing (full catalogue, federation, WebSocket, DoS). https://hacktricks.wiki/en/pentesting-web/graphql.html - note 03
4. OWASP Cheat Sheet Series, GraphQL Cheat Sheet (defenses as a test checklist). https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html - note 04
5. awes0meness, PortSwigger Labs GraphQL API Vulnerabilities Writeup (ALL LABS) - eval map. https://medium.com/@awes0me.writes/portswigger-labs-graphql-api-vulnerabilities-writeup-all-labs-a47f1a7d12cf - note 05
6. chs.us, GraphQL Security Testing Tutorial (introspection to authz; extraction tricks). https://chs.us/guides/graphql/ - note 06
7. Vaadata, GraphQL API Vulnerabilities, Common Attacks and Security Tips (downstream sinks + tooling). https://www.vaadata.com/en/blog/graphql-api-vulnerabilities-common-attacks-and-security-tips/ - note 07
8. WunderGraph, The complete GraphQL Security Guide: 13 most common GraphQL vulnerabilities. https://wundergraph.com/blog/the_complete_graphql_security_guide_fixing_the_13_most_common_graphql_vulnerabilities_to_make_your_api_production_ready - note 08

## Real-world disclosed writeup
9. Detectify / Jon Bottarini, GraphQL abuse: bypass account-level permissions through parameter smuggling (New Relic licenseKey). https://detectify.com/blog/graphql-abuse-bypass-account-level-permissions-through-parameter-smuggling - note 09

## Tools / standards referenced within the sources
- InQL (Doyensec), GraphQL Voyager, Clairvoyance, GraphQLmap, graphw00f, graphql-cop, Burp Working-with-GraphQL; SecLists endpoint list; Apollo Server (introspection + hideSchemaDetailsFromClientErrors), Relay node(id:), Apollo Federation (_service/_entities), persisted queries/APQ, Upload scalar.

## Paywalled / not used (listed for traceability)
- medium.com/@jpablo13 "The Definitive Guide to GraphQL for Bug Bounty" - Medium member-only.
- infosecwriteups.com xalgord "GraphQL Security: Critical IDOR and Authorization Bypass ($12,500 fintech)" - Medium member-only (isAccessibleForFree:false); only the free TL;DR (introspection + batch + IDOR -> read/modify financial transactions, CVSS 9.1) noted as a real-world data point, body not used.
- osintteam.blog playbook, invadel, imperva, afine, venedy, aw-junaid cheatsheet: coverage saturated by 01-09.
