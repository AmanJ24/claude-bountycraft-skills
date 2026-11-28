---
title: "uber.com may RCE by Flask Jinja2 Template Injection"
author: orange (Orange Tsai)
url: https://hackerone.com/reports/125980
date_published: 2016-03-25 (disclosed 2016-04-06)
date_scraped: 2026-11-28
platform: hackerone
disclosed_report: https://hackerone.com/reports/125980
bounty: $10,000
vuln_class: ssti
---

<!-- Raw scraped text below (trimmed to the substantive report; attachment URLs removed). Candidate #19. The canonical stored Jinja2 SSTI via a profile-name field. -->

# uber.com RCE via Flask Jinja2 SSTI (Orange Tsai, $10,000)

Target: rider.uber.com.

**Recon / trigger:** Change your profile NAME to `{{ '7'*7 }}`. You then receive a confirmation email ("Your Uber account information has been updated", from support@uber.com). In the mail body your name becomes `7777777` -> Jinja2 evaluated the expression server-side. This is a **stored / second-order** SSTI: the injection point (profile name) is separate from the render point (outgoing email body).

**Identify:** Flask template engine (Jinja2). `{{7*7}}`->49 would be ambiguous, but `{{'7'*7}}`->`7777777` (string repetition) is the Jinja2 tell vs Twig's `49`.

**Exploitation (Jinja2 object traversal / sandbox escape):** Reporter notes a length limit on the field but could still "write" Python. Payloads used:
- `{{ '7'*7 }}` - confirm evaluation
- `{{ [].__class__.__base__.__subclasses__() }}` - get all classes (object -> base object -> every subclass)
- `{{ ''.__class__.mro()[1].__subclasses__() }}` - same via method resolution order of a string (mro()[1] = object)
- `{% for c in [1,2,3] %}{{c,c,c}}{% endfor %}` - statement/loop execution
From the subclasses list, index to a class that can run OS commands (e.g. subprocess.Popen) -> RCE. Classic Jinja2 RCE chain references nVisium's "Exploring SSTI in Flask/Jinja2" parts I & II.

**Impact:** Remote Code Execution on Uber infrastructure. Weakness: Code Injection.

**Outcome:** Triaged within hours ("four days into bug bounty and we already have an awesome bug"). $10,000 bounty. Disclosed 2016-04-06. (Note: reporter blogged early; Uber asked to delay public disclosure until they validated other instances - a disclosure-etiquette lesson.)

**Generalizable lesson:** A plain text field (profile name) that is later rendered into an email template is a prime stored-SSTI sink. Probe with `{{'7'*7}}` not just `{{7*7}}` to both detect AND fingerprint Jinja2 in one shot. The render point is often asynchronous (an email), so detection requires watching a secondary channel, not the immediate HTTP response.
