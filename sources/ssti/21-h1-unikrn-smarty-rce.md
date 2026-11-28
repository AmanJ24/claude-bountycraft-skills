---
title: "Urgent: Server side template injection via Smarty template allows for RCE"
author: Kamaldeep Rajal (researcher)
url: https://hackerone.com/reports/164224
date_published: 2016 (disclosed)
date_scraped: 2026-11-28
platform: hackerone
disclosed_report: https://hackerone.com/reports/164224
bounty: not stated (noted max bounty before was $150; argued for more given full RCE)
vuln_class: ssti
---

<!-- Raw scraped text below (excerpt from 0day.krsecurity.net mirror; full report at the H1 link). Candidate #21. Stored Smarty SSTI via profile fields -> invite flow -> file read. -->

# Unikrn Smarty SSTI -> RCE / arbitrary file read

**Recon / trigger:** Entering a malicious payload as firstname, lastname and nickname (profile edit), then **inviting a user to join** causes the code to be executed in the resulting invitation email. Stored / second-order SSTI: inject in profile fields, render in the invite email.

**Steps:**
1. Started with `{7*7}` as the name -> received a template ERROR in the email (Smarty's `{...}` single-brace syntax). The error itself confirmed template rendering.
2. Recognizing the injection, confirmed the engine + version with `{$smarty.version}`.
3. Tested PHP execution with `{php}...{/php}` tags (unsandboxed Smarty allows raw PHP).
4. Used `file_get_contents` to extract `/etc/passwd`.

**Identify:** Smarty (PHP). Single-brace `{...}` syntax; `{$smarty.version}` is the Smarty-specific confirmation; `{php}` tag availability indicates an unsandboxed/old Smarty.

**Impact:** Arbitrary file read (`/etc/passwd`) and, via `{php}`, full RCE. Reporter emphasized impact vs the program's then-$150 max bounty.

**Generalizable lesson:** Same stored pattern as the Uber Jinja2 bug but in a different engine: multiple profile fields feed a later-rendered email (invite). Smarty's `{7*7}` uses single braces (not `{{...}}`); a template PARSE ERROR in the output is itself a positive detection signal when math isn't echoed. `{$smarty.version}` + `{php}` are the Smarty fingerprint and the unsandboxed-RCE gate. Even without `{php}`, `self::getStreamVariable()` reads files (see Kettle #01).
