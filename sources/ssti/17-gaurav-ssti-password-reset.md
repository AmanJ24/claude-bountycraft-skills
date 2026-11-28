---
title: "Injecting {{6*200}} to $1200 (SSTI to RCE via password-reset username)"
author: Gaurav Narwani (bug by Verneet Singh)
url: https://gauravnarwani.com/injecting-6200-to-1200/
date_published: 2019-07-02
date_scraped: 2026-11-28
platform: personal-blog
disclosed_report: none (private program)
bounty: $1,200
vuln_class: ssti
---

<!-- Raw scraped text below (trimmed). Candidate #17. Jinja2 stored SSTI via the forgot-password username field; the "fuzz the SAME value in multiple fields" insight. -->

# SSTI -> RCE via password-reset username field ($1,200, Jinja2)

**Methodology recap:** Detect (`{{7*7}}` -> 49), Identify (`{{7*'7'}}` -> 49 Twig / 7777777 Jinja2), Exploit (per-engine payloads from PayloadsAllTheThings).

**Case study (5-year-old private program, three-tier app):**
- Register page: entered username `{{7*7}}`. App treated it as a literal string everywhere (displayed `{{7*7}}`), so the register/display path was NOT vulnerable - a false-negative at the obvious sink.
- Forgot-password page: user enters email id OR username; a reset mail is sent.
- When the user enters email id / username in a SINGLE field -> mail says `...for the username {{7*7}}` (literal, not executed).
- **Key:** When the user enters their email id in BOTH the username AND email id fields -> mail body renders `49`. The payload fired only in that specific combination -> stored/second-order SSTI in the email template.
- Identify: `{{7*'7'}}` in the username -> mail renders `7777777` = Jinja2 confirmed.
- Exploited for RCE; $1,200 bounty.

**Takeaways:**
1. Always test SSTI on **username parameters in password-reset pages or any email-triggering endpoint** (same class as Uber #125980).
2. **Fuzz multiple parameters with the SAME input** - the payload didn't fire from one field alone but did when placed in both fields. The render path depended on field combination.
3. Don't give up on old/mature programs - a 5-year-old app still had a critical bug.
