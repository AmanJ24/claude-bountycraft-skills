# Acronis: reflected {{math}} = AngularJS CSTI, NOT SSTI (false-positive / limited impact)

- **Vuln type / sub-variant:** FALSE POSITIVE - client-side AngularJS template injection (CSTI) misreported as SSTI; ended as out-of-scope self-DoS.
- **Target type:** password-reset email field (`access.acronis.com/reset_password/new`); `+{{...}}` plus-address trick.
- **Recon signal:** `sudo_bash+{{8*8}}@...` reflected as `sudo_bash+64@...`; looked like SSTI.
- **Root cause:** the `{{...}}` is evaluated by AngularJS in the BROWSER, not the server. `{{this}}` -> `$SCOPE` (Angular scope) is the tell it's client-side.
- **Exploitation steps:** reporter tried `{{'a'.constructor.prototype.charAt=[].join;eval(...)}}` for XSS and `{{$$watchers}}` which only froze the reporter's own browser (self-DoS).
- **Bypasses used:** n/a.
- **Impact:** NONE server-side; only self-DoS (attacker's own browser). Closed Informative, severity None, $0; DoS out of scope.
- **Bounty:** $0 (Informative).
- **Lesson / pattern (false-positive discipline):** reflected `{{7*7}}`->49 is NOT proof of SSTI - AngularJS/Vue CSTI produces the same result in the browser. Confirm SERVER-side evaluation (value computed before the response leaves the server; `{{this}}`/`{{$root}}` returning Angular scope = CSTI). CSTI belongs to the XSS/client-side class (cross-ref the xss skill), not SSTI. Impact decides severity: no server reach + self-DoS = Informative/out-of-scope.
- **Source:**
  - Title: Self-DoS due to template injection via email field (Acronis)
  - Author: sudo_bash (OsamaTG)
  - URL: https://hackerone.com/reports/1265344
  - Date: 2021-07-16 (disclosed 2022-05-03)
  - Disclosed report: https://hackerone.com/reports/1265344
  - Raw file: `sources/ssti/24-h1-acronis-csti-false-positive.md`
