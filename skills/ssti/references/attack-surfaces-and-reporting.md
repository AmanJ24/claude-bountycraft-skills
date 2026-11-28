# Attack surfaces, impact, false positives, and reporting

Distilled from notes 01, 14, 15, 17, 19, 20, 21, 23, 24. Paraphrased.

## Where SSTI hides (attack surface catalog)

**Rendered-later sinks (the highest-yield, async render):**
- Email / notification / invite / password-reset templates: Uber profile name -> account-update email (19); Shopify "send test email" (20); Unikrn invite email from profile fields (21); Gaurav password-reset username (17). The output appears in the EMAIL, not the HTTP response.
- PDF / report / invoice generators that template user data.
- Admin "emails sent" logs where the render surfaces (14).

**Direct-reflection sinks:**
- Name / nickname / "preferred name" / display-name / subject / bio fields.
- Search terms, error-message reflections, custom greeting/signature fields.

**Intentional template editors (SSTI by design, privileged):**
- CMS / wiki / blog / marketing "edit template" features (Alfresco, XWiki, CodePen).
- Theme editors, email-template editors, custom-report builders.

**Code sinks to grep in source (when you have it):**
- Jinja2 `render_template_string` / `Template(...).render` / `from_string`
- Twig `createTemplate` / `Twig\Environment::render(userInput)`
- FreeMarker `new Template(..., new StringReader(userInput), ...)`
- Velocity `Velocity.evaluate` / `mergeTemplate`
- Handlebars / Pug / EJS `compile(userInput)` / `render(userInput)` / `reply.view({raw})`
- lodash `_.template(userInput)` (CVE-2021-23337, note 23)
Any of these with a NON-LITERAL (user-controlled) argument is a finding.

**Root cause, always:** input concatenated into the template SOURCE instead of passed as a data variable.

## Impact (escalation ladder)
1. **Expression evaluation** - `{{7*7}}` -> 49 (PoC only).
2. **Information disclosure** - config/secrets (`{{config}}`, `{{secrets.X}}`, `${JSON.stringify(process.env)}`), env vars, SECRET_KEY.
3. **Arbitrary file read** - `/etc/passwd`, source code, SSH keys (Smarty getStreamVariable, developer objects, ERB File.open).
4. **File write** - web-shell backdoor in webroot (Smarty writeFile, Twig cache).
5. **RCE** - full command execution; pivot to internal infrastructure.
6. **SSRF / internal recon** - engine HTTP-fetch builtins (`$xwiki.getURLContent`, note 01).
7. **Destructive actions** via developer objects (file deletion, note 15).

Even without RCE, file read / info disclosure / destructive developer-object actions are high severity.

## Common false positives (triage killers)
- **Reflected `{{7*7}}` -> 49 that is actually CSTI** (AngularJS/Vue, evaluated in the browser). Confirm server-side (raw response, not rendered DOM; `{{this}}`/`{{$root}}` returning Angular scope = CSTI). Acronis (24) was closed Informative for exactly this; it belongs to the `xss` skill.
- **Plain reflection with no evaluation** = XSS or nothing.
- **Literal echo at the obvious sink** = possible false NEGATIVE; the vulnerable render is elsewhere (email) or needs the payload in multiple fields (17).
- **Logic-less engine (Mustache)** substitutes `{{var}}` but evaluates nothing - not exploitable for RCE.
- **Self-DoS only** (the attacker's own browser froze) = Informative / out-of-scope (24).

## Reporting

Structure a convincing report:
1. **Detection + fingerprint** - show the probe and the evaluated result; include the discriminator (`{{7*'7'}}` -> 7777777 = Jinja2). Name the engine (and version if the error leaked it).
2. **Render channel** - state exactly where the output surfaced (which email/PDF/field/log), especially for async/stored SSTI.
3. **Proof, minimal and safe** - a benign command (`id`, `whoami`) or a bounded file read (first line of `/etc/passwd`), NOT a full dump or a destructive action. Note the constraints you worked within (field length, filtered keywords, sandbox).
4. **Escalation path + business impact** - RCE on which host, what internal access it enables, what data/secrets are reachable; for developer-object-only exploits, show the chain (read source -> find dangerous method).
5. **Rule out CSTI explicitly** so triage does not downgrade it to XSS/Informative.
6. **Remediation** - don't let users control template source; pass input as data variables; use a logic-less engine (Mustache) for user templates (Shopify's fix, note 20); minimize the template context (don't expose powerful objects); sandbox as defense-in-depth only; least privilege + container isolation.

## Disclosure etiquette (note 19)
Do not publicly blog an SSTI/RCE before the program has remediated and agreed to disclosure - premature disclosure can forfeit the bounty (Uber asked Orange Tsai to delay). Request disclosure through the program.
