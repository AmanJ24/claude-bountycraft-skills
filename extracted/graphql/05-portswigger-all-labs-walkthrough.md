# Extraction: awes0meness - PortSwigger GraphQL ALL-LABS walkthrough (eval map)

- Vuln type / sub-variant: Concrete solutions to all 5 PortSwigger GraphQL labs; directly maps techniques to driveable steps.
- Target type: PortSwigger lab apps (blog, user management).
- Recon signal: POST /graphql/v1 in HTTP history; responses carry an id; a missing id implies a hidden object.
- Exploitation steps (per lab, in-band / curl-driveable):
  1. Private posts: introspection reveals Blogpost.postPassword; query getBlogPost(id:3){postPassword}; submit the password.
  2. Accidental field exposure: getUser query takes Int! id; set id 1 -> returns administrator credentials (administrator:...); login, delete carlos.
  3. Hidden endpoint: probe suffixes; /api returns "Query not present"; confirm with /api?query=query{__typename}; introspection blocked; bypass by inserting %0a after __schema (regex only blocks "__schema{"); then getUser to find carlos id and a delete mutation with that id.
  4. Brute-force bypass: login is a mutation with per-origin rate limit; send one request with many aliases bruteforce0..N each login(input:{password,username:"carlos"}){token success}; find alias with success:true (carlos:superman).
  5. CSRF: the endpoint accepts x-www-form-urlencoded; convert the changeEmail mutation to a urlencoded body (query=...&operationName=changeEmail&variables={"input":{"email":...}}); generate an auto-submitting CSRF form, host on exploit server, deliver to victim.
- Bypasses used: introspection %0a bypass; alias batching vs rate limit; content-type x-www-form-urlencoded for CSRF.
- Impact: hidden-data read, credential disclosure -> admin, account deletion, auth-brute-force, victim email change.
- Bounty: n/a (lab walkthrough).
- One-line lesson: all 5 PortSwigger GraphQL techniques are in-band and reproducible by POSTing JSON (or urlencoded) to the single endpoint; no Burp strictly required.
- Source: awes0meness, PortSwigger Labs GraphQL Writeup (ALL LABS). https://medium.com/@awes0me.writes/portswigger-labs-graphql-api-vulnerabilities-writeup-all-labs-a47f1a7d12cf
