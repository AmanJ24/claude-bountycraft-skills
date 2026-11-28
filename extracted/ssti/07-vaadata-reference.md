# Vaadata: SSTI reference (detect/identify/prevent + Tornado error)

- **Vuln type / sub-variant:** detection + identification methodology; plaintext vs code context; prevention taxonomy.
- **Target type:** customization features: wikis, blogs, marketing, CMS; user-editable email templates.
- **Recon signal:** fuzz all fields with `${{<%[%'"}}@{%.#{<%=`; an error = potentially vulnerable; Tornado error reflects `user.nickname{{ ^ SyntaxError`.
- **Root cause:** user data interpreted as dynamic data (code) instead of fixed data.
- **Exploitation steps:**
  1. Fuzz special chars -> error.
  2. Plaintext context: `{{7*7}}`/`${7*7}`/`${{7*7}}`/`<%= 7*7 %>`/`#{7*7}` -> `49`.
  3. Code context: modify parameter to generate an error.
  4. Identify engine (error or elimination), read docs, enumerate objects/functions, get command exec / file read. FreeMarker RCE `${"freemarker.template.utility.Execute"?new()("id")}`.
- **Bypasses used:** none (reference).
- **Impact:** usually RCE + server compromise; sometimes file read, info leak, privesc; rarely not exploitable.
- **Bounty:** n/a.
- **Lesson / pattern:** multiple detection payload syntaxes per engine (`#{...}` = Ruby/Slim/Pug-ish, `${...}` = FreeMarker/JS); prevention = don't let users edit templates; logic-less (Mustache) kills RCE.
- **Source:**
  - Title: SSTI: what it is and how to prevent it
  - Author: Vaadata
  - URL: https://www.vaadata.com/en/blog/server-side-template-injection-vulnerability-what-it-is-how-to-prevent-it/
  - Date: 2021-12-29 (updated 2026)
  - Disclosed report: none
  - Raw file: `sources/ssti/07-vaadata-ssti-reference.md`
