# Uber: Flask Jinja2 SSTI via profile name ($10,000, Orange Tsai)

- **Vuln type / sub-variant:** stored/second-order SSTI (Jinja2/Python); object-traversal toward RCE.
- **Target type:** profile NAME field on rider.uber.com, rendered into a confirmation email.
- **Recon signal:** set name to `{{ '7'*7 }}` -> account-update email arrives with name = `7777777` (async render in the email body, not the HTTP response).
- **Root cause:** profile name concatenated into the outgoing-email Jinja2 template.
- **Exploitation steps:**
  1. Set name `{{ '7'*7 }}` -> email shows `7777777` (detect + fingerprint Jinja2 in one shot).
  2. `{{ [].__class__.__base__.__subclasses__() }}` or `{{ ''.__class__.mro()[1].__subclasses__() }}` to list all classes.
  3. Index to an OS-command class (subprocess.Popen) for RCE (length-limited field, but still writes Python).
  4. `{% for c in [1,2,3] %}{{c,c,c}}{% endfor %}` statement execution.
- **Bypasses used:** none; worked within a field length limit.
- **Impact:** RCE on Uber infra. Weakness: Code Injection.
- **Bounty:** $10,000.
- **Lesson / pattern:** the canonical stored Jinja2 SSTI; probe with `{{'7'*7}}` to detect AND fingerprint at once; the render point is an async email (watch the secondary channel). `__class__`->`__mro__`/`__base__`->`__subclasses__()` is the Jinja2 RCE chain.
- **Source:**
  - Title: uber.com may RCE by Flask Jinja2 Template Injection
  - Author: orange (Orange Tsai)
  - URL: https://hackerone.com/reports/125980
  - Date: 2016-03-25 (disclosed 2016-04-06)
  - Disclosed report: https://hackerone.com/reports/125980
  - Raw file: `sources/ssti/19-h1-uber-jinja2-rce.md`
