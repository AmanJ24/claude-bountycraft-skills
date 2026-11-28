---
title: "Discovering a Server-Side Template Injection Vuln in FreeMarker"
author: Synack (Exploits Explained)
url: https://www.synack.com/exploits-explained/exploits-explained-discovering-a-server-side-template-injection-vuln-in-freemarker/
date_scraped: 2026-11-28
platform: personal-blog
disclosed_report: none (pentest engagement)
bounty: not stated (pentest)
vuln_class: ssti
---

<!-- Raw scraped text below (full exploitation narrative from scrape). Candidate #14. FreeMarker via admin email-template editor + ?lower_abc filter bypass + the "test at the intended sink" insight. -->

# FreeMarker SSTI in admin email templates (Synack)

**Context:** A retest of a previously-tested application. Found a feature letting the admin user set Email Templates for different event types. The template input was a rich-text editor -> template rendering in use, ideal for SSTI.

**Key insight #1 (test at the intended sink, watch the right channel):** `${7*7}` injected into the editor did NOT immediately work. "SSTIs typically work on the place they are intended to be used." Explored further and found the app stores a record of all emails sent per event. Checked that sent-email log: a prior `${7*7}` type payload existed there and an earlier RCE payload had been injected but was never reported (missed in previous tests + analytics showed it wasn't picked up). So the author went to the template SETTING and tested `${7*7}` -> got `49` in the email event logs. The render happens asynchronously; the output surfaces in the email-event log, not the editor response.

**Identify (FreeMarker fingerprint by elimination):** The generic decision tree didn't directly cover FreeMarker. Confirmed FreeMarker via its own built-ins:
- `${"Hello " + "World"}` -> `Hello World`
- `${["one","two","three"][1]}` -> `two`
- `${"test"?length}` -> `4`
- `${.now?...}` (FreeMarker special variable) -> confirmed FreeMarker.

**RCE attempt blocked by a filter:** The standard RCE `${"freemarker.template.utility.Execute"?new()("id")}` was blocked:
`{"errors":["Data did not pass validations"],... "errorMessage":"Email template contains un-allowed content. Please adjust and try again."}` - a wordlist/keyword blocklist.

**Key insight #2 (filter bypass via ?lower_abc char-building):** Found FreeMarker's `?lower_abc` built-in (and `?upper_abc`), which converts an int to spreadsheet-column letters (6 -> "f"), allowing character-by-character reconstruction of blocked keywords. Encoded the RCE payload `${"freemarker.template.utility.Execute"?new()("id")}` as:
`${(6?lower_abc+18?lower_abc+5?lower_abc+...+5?lower_abc)?new()(9?lower_abc+4?lower_abc)}`
(`1.1?c[1]` builds a `.`; `?upper_abc` builds uppercase like `E`.) Generated variants for `whoami`, `pwd`, etc. by changing the trailing char codes.

**Impact:** RCE on the server (ran id/whoami/pwd).

**Key takeaways:**
- **Read engine docs for hidden functions** - lesser-known built-ins (`?lower_abc`, `?upper_abc`) bypass restrictive filters and achieve RCE; often overlooked.
- Test SSTI at the place the template is INTENDED to be used, and look for a secondary channel (an email-event log) where the rendered output actually appears.
- A blocklist on the editor is not a fix; char-building built-ins reconstruct any keyword without the literal blocked string.
