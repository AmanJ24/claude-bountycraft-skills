# Gaurav/Verneet: Jinja2 SSTI via password-reset username ($1200)

- **Vuln type / sub-variant:** stored/second-order SSTI (Jinja2/Python); rendered in a password-reset email.
- **Target type:** registration username field + forgot-password email flow; private 5-year-old program.
- **Recon signal:** `{{7*7}}` as username displayed literally everywhere (register/display path safe = false negative); the forgot-password email rendered it only under a specific field combination.
- **Root cause:** the password-reset email template concatenated the username; evaluated only when email id was entered in BOTH username and email fields.
- **Exploitation steps:**
  1. Register / set username `{{7*7}}` -> shown literally (not vulnerable at display).
  2. Forgot-password with the SAME value in BOTH username and email fields -> email renders `49`.
  3. Fingerprint: `{{7*'7'}}` -> email renders `7777777` = Jinja2.
  4. Exploit for RCE (standard Jinja2 object-traversal chain).
- **Bypasses used:** none; the trick was multi-field fuzzing.
- **Impact:** RCE.
- **Bounty:** $1,200.
- **Lesson / pattern:** test SSTI on username params in password-reset / email-triggering endpoints; fuzz the SAME payload across MULTIPLE fields (one field alone didn't fire). The obvious sink (register display) can be a false negative while a secondary email render is vulnerable.
- **Source:**
  - Title: Injecting {{6*200}} to $1200
  - Author: Gaurav Narwani (bug by Verneet Singh)
  - URL: https://gauravnarwani.com/injecting-6200-to-1200/
  - Date: 2019-07-02
  - Disclosed report: none (private program)
  - Raw file: `sources/ssti/17-gaurav-ssti-password-reset.md`
