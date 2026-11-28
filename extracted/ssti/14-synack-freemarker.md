# Synack: FreeMarker SSTI in admin email templates (?lower_abc filter bypass)

- **Vuln type / sub-variant:** stored/second-order SSTI (FreeMarker, Java); keyword-filter bypass via `?lower_abc` char-building.
- **Target type:** admin email-template editor (rich-text); output surfaces in a sent-email log, not the editor response.
- **Recon signal:** template-rendering feature (email templates per event). `${7*7}` did NOT work in the editor directly; the author found the sent-email LOG where prior `${7*7}` payloads rendered -> tested at the setting, got 49 in the log.
- **Root cause:** user-editable FreeMarker templates; `?new()` creates arbitrary Java objects (Execute); a keyword blocklist on the editor is not a real fix.
- **Exploitation steps:**
  1. Test at the intended sink; watch the secondary channel (email-event log) for the rendered output.
  2. Fingerprint FreeMarker by built-ins: `${"Hello "+"World"}`, `${["one","two","three"][1]}`, `${"test"?length}`, `${.now?...}`.
  3. RCE `${"freemarker.template.utility.Execute"?new()("id")}` blocked by "un-allowed content" wordlist.
  4. Bypass with `?lower_abc` (6->"f") to rebuild the blocked payload char-by-char; generated id/whoami/pwd variants.
- **Bypasses used:** `?lower_abc`/`?upper_abc` char-building; `1.1?c[1]` for a dot.
- **Impact:** RCE (ran id/whoami/pwd).
- **Bounty:** not stated (pentest; the earlier RCE payload had been missed in a prior test).
- **Lesson / pattern:** test SSTI where the template is INTENDED to render and find the secondary channel; read engine docs for hidden built-ins (`?lower_abc`) to beat blocklists; a keyword blocklist reconstructs trivially.
- **Source:**
  - Title: Discovering an SSTI Vuln in FreeMarker
  - Author: Synack (Exploits Explained)
  - URL: https://www.synack.com/exploits-explained/exploits-explained-discovering-a-server-side-template-injection-vuln-in-freemarker/
  - Date: n/a
  - Disclosed report: none (pentest)
  - Raw file: `sources/ssti/14-synack-freemarker-email-templates.md`
