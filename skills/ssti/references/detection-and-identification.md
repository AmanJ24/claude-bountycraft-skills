# Detection and engine identification

Distilled from notes 01, 03, 04, 05, 07, 17, 19, 24. Paraphrased; sources in `../sources.md`.

## Two contexts (each needs its own detection)

**Plaintext context** - input rendered freely into output (often mistaken for XSS). Probe with arithmetic in each engine's syntax; an evaluated result confirms server-side execution:
- `{{7*7}}` -> `49` (Jinja2, Twig, Handlebars-no*, Nunjucks)
- `${7*7}` -> `49` (FreeMarker, JSP EL, Thymeleaf-ish, lodash/JS `${}`)
- `${{7*7}}`, `#{7*7}` (Ruby/Slim/Pug), `<%= 7*7 %>` (ERB/EJS), `@(7*7)` (Razor), `{{= 7*7}}` / `*{7*7}` variants
- `#set($x=7*7)$x` -> `49` (Velocity)

**Code context** - input lands inside a statement (e.g. a variable name). No XSS, looks like a hashmap lookup. Steps:
1. Confirm no direct XSS: `greeting=data.username<tag>` -> blank / encoded / error.
2. Break out of the statement and inject after it: `greeting=data.username}}<tag>` -> `Hello Carlos<tag>` = SSTI. (Use the engine's close token: `}}`, `%>`, `#}`.)

## The polyglot fuzz string
Send into every field; a raised exception / template stack trace flags a parsing engine:
```
${{<%[%'"}}%\
${{<%[%'"}}@{%.#{<%=
```
Errors only show when the app does not suppress them.

## Identify the engine

**Preferred: force an error.** Invalid syntax often makes the engine name itself (and sometimes the version):
- ERB (Ruby): `<%=foobar%>` -> ``(erb):1:in `<main>': undefined local variable or method `foobar' ... (NameError)``
- Tornado (Python): `{{` -> `... tornado/template.py ... SyntaxError: invalid syntax`
- Twig (PHP): `Twig\Error\SyntaxError`
- Freemarker (Java): `freemarker.core.ParseException`
- Velocity (Java): `ParseErrorException`

**Decision-tree discriminators** (when errors are suppressed, test by elimination):
- `{{7*7}}` succeeds -> `{{7*'7'}}`: `49` = **Twig/PHP**; `7777777` = **Jinja2/Python** (string repetition). (Notes 03, 17.)
- `${7*7}` succeeds, `{{7*7}}` fails -> **FreeMarker / JSP-EL / Thymeleaf** family.
- `<%= 7*7 %>` succeeds -> **ERB (Ruby)** or **EJS (Node)**.
- `#{7*7}` succeeds -> **Ruby (Slim/Haml)** / **Pug**.
- `{{7*7}}` does NOT evaluate arithmetic -> likely **Handlebars/Mustache (Node)**: probe `{{this}}` / `{{this.__proto__.constructor.name}}` -> `[object Object]` / `Object` confirms Node (note 20).
- Never conclude from a single payload - the same payload can succeed in multiple engines.

**Polyglot detection** (Hildebrand 2023, via note 10): one request testing many engines at once, but only for simple injection contexts.

## Confirm it is SERVER-side (not CSTI) - critical
Reflected `{{7*7}}` -> `49` can be **client-side AngularJS/Vue (CSTI)**, evaluated in the browser, which is an XSS-class bug, not SSTI (note 24). Checks:
- Is the value computed before the HTTP response leaves the server (view source of the raw response, not the rendered DOM)?
- `{{this}}` / `{{$root}}` / `{{constructor.constructor('return 1')()}}` returning an Angular scope (`$SCOPE`) or running in the DOM = CSTI.
- Does the output appear in a NON-browser channel (an email body, a generated PDF, a server log)? That is strong evidence of server-side rendering.
If it is CSTI, hand it to the `xss` skill and report it as client-side.

## Secondary render channels
The evaluated output frequently does NOT appear in the immediate HTTP response. Watch for:
- Confirmation / notification / invite / password-reset EMAILS (notes 14, 17, 19, 20, 21).
- Generated PDFs / reports / invoices.
- Admin logs of "emails sent" (note 14 - the only place the render surfaced).
- A literal echo at the obvious sink can be a false negative; the vulnerable render is elsewhere, and may require the same payload in MULTIPLE fields (note 17).
