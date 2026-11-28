# SensePost: NoSQL error-based injection (novel fast full-doc exfil)

- **Vuln type / sub-variant:** error-based NoSQLi (novel) - dump whole documents (incl. unknown field names) via thrown JS errors; `$expr`/`$function` variants.
- **Target type:** apps that LEAK the NoSQL server's error messages to the user; `$where` sinks or syntax-injection points.
- **Recon signal:** a NoSQL error message appears in the response.
- **Root cause:** `$where` evaluates JS; `throw` surfaces the `this` document in the error; app leaks DB errors.
- **Exploitation steps:**
  1. Full-doc exfil: `throw new Error(JSON.stringify(this))` -> first document in the error.
  2. Into existing `$where`: `'; throw new Error(JSON.stringify(this));'` (escape + `;` + throw + `;` + fix quote; or null-byte).
  3. Add own `$where` (syntax injection): `","username":{"$ne":""},"$where":"throw new Error(JSON.stringify(this))`.
  4. Paginate: `if(this._id>'<last_id>'){throw new Error(JSON.stringify(this))}` (bump `_id` each round).
  5. Without `$where`: `"$expr":{"$toInt":["$username"]}` (cast error shows the value); or `$expr`+`$function` with `throw`.
- **Bypasses used:** duplicate-key username redefine; `_id` paginator; `$expr`/`$toInt` works even where `$where` JS is disabled.
- **Impact:** fast exfiltration of entire documents including unknown field names (vs slow boolean/time blind).
- **Bounty:** n/a (research).
- **Lesson / pattern:** error-based NoSQLi is the fast analogue to error-based SQLi (NoSQLi has no UNION). Prerequisite = DB error leakage (which is why "generalize DB error messages" is a real mitigation, cf. Rocket.Chat note 14). `$expr`+`$toInt` survives disabled server-side JS.
- **Source:**
  - Title: NoSQL error-based injection
  - Author: Reino Mostert (SensePost)
  - URL: https://sensepost.com/blog/2025/nosql-error-based-injection/
  - Date: 2025-03-15
  - Disclosed report: none
  - Raw file: `sources/nosqli/16-sensepost-error-based.md`
