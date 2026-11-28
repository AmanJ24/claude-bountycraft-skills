---
name: ssti
description: Use when user input may reach a template engine as template source rather than as data: a value that is echoed back after evaluating (`{{7*7}}` -> 49, `${7*7}` -> 49, `<%= 7*7 %>` -> 49), a field later rendered into an email/PDF/notification, a CMS/wiki/marketing "edit template" feature, a name/profile/subject field, or any sink like render_template_string / _.template / createTemplate / new Template(StringReader(input)). Covers detecting SSTI and distinguishing it from XSS and client-side (CSTI), fingerprinting the engine, reading the template-engine docs to find RCE, exploring and chaining objects (Jinja2 `__subclasses__`, Node `__proto__.constructor`, Velocity `$class`, developer-supplied objects), sandbox escape, filter/WAF bypass (chr/`?lower_abc`/block+map/char-building), blind exploitation (time-based, error-based, boolean-error-based), escalation to file read/write and RCE, false positives, and reporting. Research/methodology only: it does not send requests to live targets.
---

# Server-Side Template Injection (SSTI)

Synthesized from 15 real writeups and references (the Kettle PortSwigger Research paper + Web Security Academy, the Intigriti and YesWeHack advanced guides, Vaadata, the "Successful Errors" blind-SSTI research, a FreeMarker filter-bypass pentest, a sandbox-escape lab, and disclosed findings: Uber's Flask/Jinja2 RCE, Shopify's Handlebars RCE, Unikrn's Smarty file-read, a Jinja2 password-reset bug, the lodash `_.template` CVE, and an Acronis report that was actually client-side). Every pattern traces to `sources.md`. Disclosed impact ran from Informative (a mislabeled client-side bug) to Critical (full RCE, bounties of $10,000).

**The one idea:** SSTI happens wherever user input is concatenated into a template as part of the template *source*, not passed in as a *data variable*, so the engine evaluates it. To find and exploit it, answer three questions: **(1) is my input being evaluated server-side** (the engine ran `{{7*7}}`, not the browser), **(2) which engine is it** (the fingerprint decides the syntax and the RCE gadget), and **(3) what can I reach from inside it** (builtins, globals, developer-supplied objects, a path back to the runtime). Detect, identify, then Read the docs, Explore the environment, and Attack.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. Real testing needs an authorized, in-scope program and accounts/data you control. "Confirming" SSTI often means executing code on, or reading files from, real production infrastructure: prove it with the smallest safe payload (`{{7*7}}`, a benign `id`), never run destructive commands, exfiltrate real data, or pivot to internal services outside an explicitly authorized engagement (see `../../CLAUDE.md`).

**Scope boundary:** this skill is SERVER-side template injection. **CSTI** (client-side template injection, AngularJS/Vue, evaluated in the browser) is a different root cause that leads to XSS, cross-referenced to the `xss` skill, not covered here (and is a common false positive, see §5). Expression Language injection (Spring SpEL, OGNL) shares the reflection-to-RCE mechanics and is adjacent. Pure reflected `{{...}}` with no server evaluation is XSS, not SSTI.

## 1. Recognize it

SSTI is the input that comes back *computed*: you send `{{7*7}}` and get `49`, or you send template syntax and the server errors with a template stack trace. The first tells are an evaluated arithmetic result, a template-engine error, or output that appears in a secondary channel (an email, a PDF, a log) rather than the immediate response.

Detection probes (from notes 01, 03, 05, 07):
- Fuzz any field with the polyglot `${{<%[%'"}}%\` (or `${{<%[%'"}}@{%.#{<%=`). A raised exception / template stack trace means the syntax is being parsed.
- Plaintext context: a math payload in the engine's syntax (`{{7*7}}`, `${7*7}`, `${{7*7}}`, `<%= 7*7 %>`, `#{7*7}`) returns `49`.
- Code context (input lands inside a statement, e.g. a variable name): no XSS, looks like a hashmap lookup; break out with `}}` (or the engine's close token) then inject an HTML tag: `username}}<tag>` renders `... <tag>`.
- A template error that names the engine/version (ERB `NameError`, Tornado `SyntaxError`, Twig `Twig\Error`) both confirms and fingerprints it.

## 2. Where it hides

Anywhere input reaches a template *source*. The highest-yield spots are features that render user text later or by design. Full catalog in `references/attack-surfaces-and-reporting.md`.

The recurring real-world sinks (notes 14, 17, 19, 20, 21, 23):
- **Email / notification / invite templates** rendered asynchronously (Uber profile name, Shopify "test email", Unikrn invite, Gaurav password-reset). The output appears in the EMAIL, not the HTTP response, so watch the secondary channel.
- **Name / profile / subject / "preferred name" fields** that are echoed into a later template.
- **Intentional template editors**: CMS/wiki/marketing "edit template" features, PDF/report generators, theme editors (privileged-user SSTI by design).
- **Library/dependency sinks**: `render_template_string`, `_.template`, `createTemplate`, `new Template(StringReader(input))`, `Velocity.evaluate`, `compile(userInput)` with a non-literal argument.

## 3. Test methodology

The Kettle methodology: **Detect -> Identify -> Exploit (Read, Explore, Attack)** (notes 01, 03, 04).

1. **Detect** - fuzz the polyglot, then confirm context with a math payload (plaintext) or a `}}`/`%>` breakout (code). Confirm it is SERVER-side (see §5), not the browser.
2. **Identify** - trigger a template error (it often names the engine), or use the decision tree. Key discriminator: `{{7*'7'}}` -> `49` in Twig, `7777777` in Jinja2; `<%= 7*7 %>` is ERB; `${7*7}` is FreeMarker/JSP-ish; `#{7*7}` is Ruby/Slim; Handlebars does not evaluate arithmetic (probe `{{this.__proto__.constructor.name}}` instead). Never conclude from a single response.
3. **Read** - read the engine docs: basic syntax, the "Security" section (a cheat sheet of what to abuse), builtins/filters/globals, enabled plugins. One disclosed zeroday came purely from doc-reading.
4. **Explore** - find the `self`/namespace/environment object, enumerate variables (`{{_context|keys|join(',')}}` in Twig, var-name bruteforce elsewhere), and pay special attention to undocumented developer-supplied objects.
5. **Attack** - escalate: object chain to the runtime (Jinja2 `__subclasses__`, Velocity `$class`, Node `mainModule`), a documented RCE builtin (FreeMarker `?new()`, Smarty `{php}`, Mako `os.popen`), or a developer object (file read, destructive action). Prove with a benign PoC. Engine-by-engine payloads in `references/engine-payloads.md`; sandbox/object chains in `references/sandbox-escape-and-object-chains.md`.

## 4. Known bypass / evasion patterns

When auto-escaping, quote filters, sandboxes, or keyword blocklists get in the way, native engine features rebuild what you need (notes 06, 14, 05, 15). Summary; full list in `references/blind-and-filter-bypass.md`.
- **No quotes / auto-escape:** build strings from numbers - Python/Mako/Smarty/Blade `chr()`, Groovy `(char)`, FreeMarker `?lower_abc`/`?upper_abc`, Jinja2 globals-string slicing, Twig `block`+`_charset`+`split`+`map`.
- **Keyword blocklist:** char-building reconstructs the blocked token (FreeMarker `?lower_abc` beat an "un-allowed content" filter); `|attr()` / `request`-indirection in Jinja2.
- **Sandbox:** chain an allowed object/method back to the runtime (Twig `_self.displayBlock` / `|sort`/`|map` filter-as-function; Velocity `$class.inspect`; developer-supplied objects). On a hardened engine that blacklists the *execution* primitives but leaves *lookups* open (e.g. modern FreeMarker `DefaultMemberAccessPolicy`: `newInstance`/`invoke` blocked, `getProtectionDomain`/`loadClass`/`getMethod` allowed), drop reflection and chain direct getters to a static file read (`...getProtectionDomain().getCodeSource().getLocation()...openStream().readAllBytes()`).
- **Blind (no rendered output):** time-based (`sleep`), error-based (reflect output in an error, e.g. Python `getattr("",OUTPUT)`), boolean-error-based blind (conditional error), and generic detection `(1/0).zxy.zxy`.

## 5. Common false positives

- **Reflected `{{7*7}}` -> 49 is NOT automatically SSTI.** AngularJS/Vue **CSTI** evaluates it in the browser and yields the same `49` (note 24, Acronis - closed Informative). Confirm the value is computed BEFORE the response leaves the server; `{{this}}`/`{{$root}}` returning an Angular `$SCOPE`/scope object means CSTI, which belongs to the `xss` skill.
- **Plain reflection of `{{...}}` with no evaluation** is XSS or nothing, not SSTI.
- **A literal echo** (`{{7*7}}` shown as `{{7*7}}`) at the obvious sink can be a false negative, not a false positive: the render may happen elsewhere (an email), so check secondary channels and multi-field combinations (note 17).
- **"Works as designed" is not safe:** a template sink fed untrusted input is still a vuln (lodash `_.template` -> CVE-2021-23337, note 23).
- **Impact gates severity:** evaluation with no server reach and only self-DoS (the attacker's own browser) is Informative / out-of-scope (note 24).

## 6. Reporting

Lead with proven server-side impact, smallest safe PoC first. Full guidance in `references/attack-surfaces-and-reporting.md`.
- Show the **detect + fingerprint** step (`{{7*'7'}}` distinguishing Jinja2/Twig), name the engine, and the **render channel** (which email/PDF/field surfaced the output).
- Prove execution with a benign command (`id`) or a bounded file read, not a full dump or a destructive action. Note the length/char constraints you worked within.
- State the escalation path (RCE, file read/write, SSRF, secret disclosure) and why it matters (pivot into internal infra). For a developer-object-only exploit, show the chain (read source -> find a dangerous method).
- Rule out CSTI explicitly so triage doesn't downgrade it.

## 7. Sources

See `sources.md` for the full list (15 writeups/references, with the extracted-note links).
