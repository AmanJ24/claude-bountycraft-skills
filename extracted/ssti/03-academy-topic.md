# PortSwigger Academy: SSTI topic (detect + fingerprint + impact)

- **Vuln type / sub-variant:** SSTI detection methodology; plaintext vs code context; engine identification.
- **Target type:** any user-input-to-template path; esp. intentional template-editing features (content editors).
- **Recon signal:** fuzz with `${{<%[%'"}}%\` -> an exception = possible SSTI. Plaintext: `?username=${7*7}` -> `Hello 49`. Code: `?greeting=data.username}}<tag>` -> `Hello Carlos<tag>`.
- **Root cause:** user input concatenated into a template instead of passed as data (accidental, like SQLi in bad prepared statements; or intentional template editing).
- **Exploitation steps:**
  1. Fuzz special chars to trigger an exception.
  2. Determine context (plaintext math payload vs code-context breakout).
  3. Identify engine: invalid syntax -> self-identifying error (ERB NameError example); else math-operation decision tree.
- **Bypasses used:** none (detection-focused).
- **Impact:** RCE / full back-end control at the severe end; even without RCE, read access to sensitive data + arbitrary files.
- **Bounty:** n/a.
- **Lesson / pattern:** `{{7*'7'}}` -> 49 Twig / 7777777 Jinja2; never conclude the engine from a single response. SSTI goes unnoticed because only auditors explicitly looking for it find it.
- **Source:**
  - Title: Server-side template injection (Web Security Academy)
  - Author: PortSwigger
  - URL: https://portswigger.net/web-security/server-side-template-injection
  - Date: n/a
  - Disclosed report: none
  - Raw file: `sources/ssti/03-portswigger-academy-topic.md`
