# HackerOne #506646 - Starbucks: Webshell via File Upload (johnstone, 2019)
Source: https://hackerone.com/reports/506646
Scraped: 2026-11-29 | Disclosed 2019-11-13 | Weakness: OS Command Injection | Severity Critical (10.0) | Resolved

## Target type
ecjobs.starbucks.com.cn resume/avatar upload (ASP.NET, IIS). Endpoint `/recruitjob/hxpublic_v6/hxdynamicpage6.aspx?_hxpage=hxsm_v6/hxsm_file_upload_process.hxpage.xhtml&max_file_size_kb=1024&allow_file_type_list=jpg;gif;png;`.

## Root cause / bypass (trailing space)
The avatar upload checks the filename extension against `allow_file_type_list=jpg;gif;png`. Bypass: in the multipart `filename`, use `.asp ` with a TRAILING SPACE (e.g. `shell.asp `). The type check sees `asp ` (not in the list... actually it passes because the check is on the literal and Windows then strips the trailing space when saving), so the file is written as `.asp` -> IIS executes it as ASP. Classic Windows trailing-space/dot strip discrepancy.

## Exploitation
Uploaded ASP webshell saved to `/recruitjob/tempfiles/temp_uploaded_<guid>.asp`. Then `GET .../temp_uploaded_<guid>.asp?getsc=dir d:\TrustHX\STBKSERM101\www_app /d/s/b` -> runs `dir` on the server (webshell executes the `getsc` param as an OS command). Read source: `?getsc=type d:\...\new_application_concurrent_test__svc.cs` -> C# source disclosed.

## Second finding (bonus)
Deleting the `allow_file_type_list` parameter entirely -> the `hxsm_file_upload_process` endpoint didn't check it's a picture -> upload docx/xls/csv -> XXE (XML-based office formats parsed server-side). (Cross-ref xxe skill.)

## Impact
RCE on the server (OS command exec via webshell), full source + DB + internal-network access. Critical 10.0. Awarded a bounty (RCE = significant info disclosure, in-scope).

## Fix
Strict allowlist of file types (jpg/png/gif only); johnstone's recommended fix: re-encode uploads to base64 then transcode server-side to a picture + verify it's an image.

## Lesson / pattern
Windows strips a TRAILING SPACE (or dot) from a filename when saving, so `shell.asp ` (space) or `shell.asp.` bypasses an extension check that matches the literal string but then saves to a Windows filesystem. Resume/avatar upload on job/HR portals is prime RCE surface. A removable `allow_file_type_list`-style client-driven parameter is a second bypass (remove the restriction entirely). Chain to XXE when the server parses office/XML formats.
