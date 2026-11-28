# SSTI skill evals

Validation of `skills/ssti/SKILL.md` against PortSwigger Web Security Academy SSTI labs (live, agent-run, user-authorized PortSwigger exception). Research/methodology skill; these labs are the authorized target for confirming the methodology actually finds/solves the vuln.

## Planned cases (apprentice -> EXPERT)

| # | Lab | Level | Engine | Skill branch tested |
|---|-----|-------|--------|---------------------|
| 01 | Basic server-side template injection | Practitioner | ERB (Ruby) | detect `<%=7*7%>`, read docs, RCE `<%= system(...) %>`, delete morale.txt |
| 02 | Basic SSTI (code context) | Practitioner | Tornado/Django-ish | code-context breakout `}}`/`%>`, RCE |
| 03 | SSTI using documentation | Practitioner | unknown (read docs) | Identify -> Read-docs branch (dangerous builtin) |
| 04 | SSTI in an unknown language with a documented exploit | Practitioner | Handlebars (Node) | fingerprint non-arithmetic engine, use a documented exploit |
| 05 | SSTI with information disclosure via user-supplied objects | Practitioner | Django | Explore -> developer object -> leak SECRET_KEY |
| 06 | SSTI in a sandboxed environment | EXPERT | Freemarker | object chain / sandbox escape |
| 07 | SSTI with a custom exploit | EXPERT | Jinja2/Python | developer-object chain custom exploit (matches note 15 pattern) |

## Harness notes / expected limits
- Labs that require deleting a file or running a command are solvable fully in-browser.
- No OAST/Collaborator dependence expected for these labs (SSTI labs render output or act on the server directly), unlike the SSRF/SQLi-blind labs. Blind error-based/boolean-error-based techniques (note 10) are documented but not directly lab-backed here.
- Per prior-skill harness experience: browser extension can set form fields but cannot overwrite HttpOnly cookies; these SSTI labs use normal params, so no cookie-injection blocker expected.

## Status
PENDING - cases staged, not yet run. Run requires Chrome + the user's logged-in PortSwigger session.
