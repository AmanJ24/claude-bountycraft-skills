# HackerOne #710654 - U.S. DoD: XXE with RCE potential (CVE-2017-3548, Oracle PeopleSoft) (sp1d3rs, 2019)
Source: https://hackerone.com/reports/710654
Scraped: 2026-11-29 | Disclosed 2024-07-19 | Weakness: XXE | Severity High (7-8.9) | Resolved

## Target type
Oracle PeopleSoft Integration Broker. Endpoint: POST /PSIGW/PeopleSoftServiceListeningConnector (accepts application/xml). Known CVE-2017-3548 (PeopleSoft XXE).

## Exploitation chain (XXE -> SSRF -> Apache Axis service deploy -> RCE)
1. XXE in the listening connector lets the server fetch URLs. Attacker finds the PeopleSoft instance also listens on localhost:80.
2. Use the XXE/SSRF to reach the internal `/pspc/services/AdminService` (Apache Axis admin service), which is only bound to localhost.
3. The DOCTYPE SYSTEM identifier points at the AdminService URL with a URL-encoded Axis deployment descriptor as the `method` parameter - deploying a new Axis service `h1testservice` with `provider="java:RPC"`, className `org.apache.pluto.portalImpl.Deploy`, allowedMethods `*`:
```
<!DOCTYPE a PUBLIC "-//B/A/EN" "http://localhost:80/pspc/services/AdminService?method=<url-encoded Axis wsdd deployment creating h1testservice>">
```
4. Result: new service created at https://TARGET/pspc/services/h1testservice -> proven ability to deploy arbitrary Apache Axis services = RCE (reporter referenced #227880 for the shell-drop step but stopped at service creation).

## Root cause
XML parser on the integration endpoint resolves external SYSTEM identifiers (DOCTYPE PUBLIC/SYSTEM) -> SSRF to localhost-only admin service -> Axis service deployment -> code execution.

## Impact
Remote code execution + internal network access. PeopleSoft is widely deployed (gov/enterprise HR/ERP).

## Lesson / pattern
XXE's SSRF capability reaches localhost-bound admin interfaces that are "firewalled" from outside. A DOCTYPE SYSTEM URL can carry a full attack (URL-encoded) against an internal service, not just file read. Known-product XXE CVEs (PeopleSoft, WebLogic, etc.) are high-value: fingerprint the product, pull the public PoC. SYSTEM identifiers can be PUBLIC-form (`PUBLIC "id" "URL"`), not just SYSTEM.
