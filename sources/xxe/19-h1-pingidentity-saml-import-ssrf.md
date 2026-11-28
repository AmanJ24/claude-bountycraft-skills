# HackerOne #324005 - Ping Identity: SSRF on SAML Application - Import via URL (ziot/Brett Buerhaus, 2018)
Source: https://hackerone.com/reports/324005
Scraped: 2026-11-29 | Disclosed 2019-03-26 | Weakness: SSRF | Severity Medium 6.1 | Bounty $450

## Target type
PingOne Identity admin "My Applications" -> Add SAML Application. The feature imports SAML metadata (XML) either by file upload OR "use URL". The URL import uses Java 1.8 to fetch the supplied URI server-side. (SAML metadata is XML; the import-by-URL path is the SSRF primitive; SAML metadata upload is also classic XXE surface.)

## Recon signal
An "import metadata via URL" option alongside file upload. Server-side fetch of an attacker URL that "functions as intended" - hard to tell if it's a bug until error responses reveal internal reachability.

## Steps
Add Application -> next to Upload metadata choose "or use URL" -> supply:
- https://localhost -> "issuer of the server X.509 certificate ... not in PingOne's trusted authority list" (TLS reached localhost)
- https://localhost:22 -> "We could not connect" (port closed/non-TLS)
- http://169.254.169.254/latest/meta-data/ -> `<ajax-response><redirect><![CDATA[../error]]></redirect></ajax-response>` (reachable)
- http://169.254.169.254/latest/meta-data/a -> "could not connect" (404-ish)
Differential error responses = a blind SSRF oracle for internal host/port mapping.
Follow-up: hit http://art01.corp.pingidentity.com:8080/artifactory/... - distinct responses proved reach into *.corp.pingidentity.com internal network.

## Root cause
Server-side fetch of a user-supplied URI (SAML metadata import) without SSRF controls; error messages leak connection success/failure (oracle).

## Impact
Blind SSRF: reach internal IPs/hostnames + AWS metadata (169.254.169.254) behind security groups. Recon/mapping of internal services; escalation potential against internal APIs / old ElasticSearch.

## Lesson / pattern
SAML metadata import (by URL or by upload) is a recurring XXE/SSRF surface in SSO/IdP products. "Import via URL" of an XML doc = SSRF; "import via upload" of SAML XML = classic/blind XXE. Use error-message differentials as a blind oracle. (Cross-ref chs.us CVE list: Spring Security SAML XXE CVE-2023-34034 / CVE-2024-22257.)
