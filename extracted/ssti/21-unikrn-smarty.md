# Unikrn: Smarty SSTI via profile fields -> invite email (file read + RCE)

- **Vuln type / sub-variant:** stored/second-order SSTI (Smarty/PHP, unsandboxed); file read + `{php}` RCE.
- **Target type:** firstname/lastname/nickname profile fields rendered in an invitation email (invite-a-user flow).
- **Recon signal:** `{7*7}` (single-brace Smarty syntax) as the name -> a template PARSE ERROR arrives in the email (error itself = detection signal when math isn't echoed).
- **Root cause:** profile fields concatenated into the Smarty invite-email template; old/unsandboxed Smarty allows `{php}`.
- **Exploitation steps:**
  1. `{7*7}` as name -> template error in the invite email.
  2. `{$smarty.version}` confirms engine + version.
  3. `{php}...{/php}` tags run raw PHP (unsandboxed).
  4. `file_get_contents` to read `/etc/passwd`.
- **Bypasses used:** none (unsandboxed); even sandboxed, `self::getStreamVariable()` reads files (per Kettle).
- **Impact:** arbitrary file read (/etc/passwd) + RCE via `{php}`.
- **Bounty:** not stated (argued up from the program's then-$150 max given full RCE).
- **Lesson / pattern:** multiple profile fields -> a later invite email is a stored-SSTI sink; Smarty uses single braces `{...}` (not `{{...}}`); a parse ERROR in the output is positive detection; `{$smarty.version}` + `{php}` are the Smarty fingerprint + unsandboxed-RCE gate.
- **Source:**
  - Title: SSTI via Smarty allows RCE
  - Author: Kamaldeep Rajal
  - URL: https://hackerone.com/reports/164224
  - Date: 2016 (disclosed)
  - Disclosed report: https://hackerone.com/reports/164224
  - Raw file: `sources/ssti/21-h1-unikrn-smarty-rce.md`
