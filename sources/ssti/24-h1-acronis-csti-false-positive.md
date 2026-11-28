---
title: "Self-DoS due to template injection via email field in password reset form (Acronis) - SSTI vs CSTI false positive"
author: sudo_bash (OsamaTG)
url: https://hackerone.com/reports/1265344
date_published: 2021-07-16 (disclosed 2022-05-03)
date_scraped: 2026-11-28
platform: hackerone
disclosed_report: https://hackerone.com/reports/1265344
bounty: none (closed Informative, severity None)
vuln_class: ssti
---

<!-- Raw scraped text below (trimmed to the substantive exchange; attachment URLs removed). Candidate #24. THE false-positive / limited-impact example: reflected {{math}} that is actually client-side AngularJS (CSTI), ending in out-of-scope self-DoS. -->

# Acronis "template injection" -> actually CSTI self-DoS (Informative, $0)

**Reported as:** "Template Injection" in the password-reset email field at `access.acronis.com/reset_password/new`.

**The probe + trap:** Payload `sudo_bash+{{8*8}}@wearehackerone.com` in the email field reflected back on the page as `sudo_bash+64@wearehackerone.com`. The reporter initially claimed SSTI. Math being evaluated looks like SSTI, BUT:
- `{{7*7}}` -> `49`, `{{9*9}}` -> `81`, `{{this}}` -> `"$SCOPE"`.
- `{{this}}` returning `$SCOPE` is the tell that this is **AngularJS client-side template injection (CSTI)**, evaluated in the BROWSER, not on the server. The reporter themselves later reframed it as "AngularJS CSTI may lead to XSS".

**Why it was rejected:**
- Triager: "there do not appear to be any security implications... falls under Informative ('Ability to send emails with some user input without any limits')."
- Reporter tried to prove XSS with `{{'a'.constructor.prototype.charAt=[].join;eval('x=1}}};alert(1)//');}}` and a DoS via `{{$$watchers}}` that froze the reporter's OWN browser (6 GB RAM, repeated reboots).
- Triager: "This looks like temporary **self-DoS**, and DoS is clearly listed as out of scope." Closed **Informative**, severity None, $0.

## Why this is in the skill (false-positive discipline)
1. **Reflected `{{math}}`->result is NOT proof of SSTI.** AngularJS/Vue CSTI evaluates `{{7*7}}` in the browser and produces the same `49`. Confirm server-side execution: the value must be computed BEFORE the HTTP response leaves the server (test where the response is NOT re-rendered by client-side JS; check for the Angular `ng-app`/`$SCOPE` tells; `{{this}}`/`{{$root}}` returning Angular scope objects = CSTI).
2. **CSTI belongs to the XSS/client-side class**, not SSTI. Cross-reference the `xss` skill; don't report it as SSTI/RCE.
3. **Impact decides severity.** An injection with no server-side reach and only self-DoS (attacker's own browser) is Informative / out-of-scope. Prove meaningful impact (stored XSS hitting other users, or actual server-side RCE/file-read) before claiming it.
4. Email-field reflection with a `+{{...}}` plus-address trick is a common place to see this CSTI-looking behavior.
