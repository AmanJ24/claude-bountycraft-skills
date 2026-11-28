# Successful Errors: Error-Based + Boolean Error-Based Blind SSTI (novel)

- **Vuln type / sub-variant:** blind SSTI/code injection output exfiltration; Error-Based (reflect output in an error) + Boolean Error-Based Blind (conditional error); universal language-agnostic detection.
- **Target type:** blind injection contexts where the result isn't rendered (e.g. Dust.JS eval'd `if` condition, Twig `|sort`/`|map` filter whose return is internal); apps with verbose errors (Error-Based) or suppressed errors (Boolean).
- **Recon signal:** code runs but output never appears on the page; time-based works but you must guess OS-cmd syntax.
- **Root cause:** most SSTI payloads render output or only prove execution; blind contexts discard the result.
- **Exploitation steps:**
  1. Generic detect (any language): `(1/0).zxy.zxy` -> error; read language from the error text/keywords.
  2. Error-Based (expression-only, reflect arbitrary-length output): Python `getattr("", OUTPUT)` / Jinja2 `{{cycler.__init__.__globals__.__builtins__.getattr("", OUTPUT)}}` or `{% include OUTPUT %}`; PHP `call_user_func(OUTPUT)` (fatal error reflects) + `shell_exec()` for full cmd output; similar Ruby/NodeJS/Elixir/Java.
  3. Boolean Error-Based Blind (errors suppressed): conditionally trigger an error in the FALSE branch (like SQLi `CASE WHEN...ELSE json('') END`); extract value bit by bit. Automate error detection by comparing response params to a numeric-payload baseline (code, length, time, headers, etc.; stable = within 5%); use two pairs of near-identical payloads to dodge WAF/random false positives.
- **Bypasses used:** avoid statements/ternary (unsupported in many contexts); invalid prefix (`Y:/A:/`) so valid output still errors; avoid syntax errors (they interrupt before your code runs).
- **Impact:** output exfiltration + boolean extraction from otherwise-blind SSTI/code injection, without guessing the language.
- **Bounty:** n/a (research; SSTImap 1.3.0+; CVEs cited: Twig CVE-2022-23614, JSONPath-Plus CVE-2025-1302, expr-eval CVE-2025-13204).
- **Lesson / pattern:** first new SSTI exploitation techniques since Kettle 2015; blind != unexploitable. Reflecting errors come from nonexistent files/attrs/functions and null/undefined interactions, NOT syntax errors.
- **Source:**
  - Title: Successful Errors: New Code Injection and SSTI Techniques
  - Author: vladko312 (SSTImap author)
  - URL: https://github.com/vladko312/research_successful_errors
  - Date: 2026-02-22 (v1.1)
  - Disclosed report: none
  - Raw file: `sources/ssti/10-successful-errors-blind-ssti.md`
