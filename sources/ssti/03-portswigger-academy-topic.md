---
title: "Server-side template injection (Web Security Academy topic)"
author: PortSwigger Web Security Academy
url: https://portswigger.net/web-security/server-side-template-injection
date_scraped: 2026-11-28
platform: portswigger
disclosed_report: none
bounty: not stated
vuln_class: ssti
---

<!-- Raw scraped text below. Public reference. Candidate #03. Detection + fingerprinting + impact. -->

# SSTI (Academy topic)

SSTI = attacker uses native template syntax to inject a payload into a template, executed server-side. Occurs when user input is concatenated directly into a template rather than passed in as data. Delivered + evaluated server-side, so much more dangerous than client-side template injection.

## Impact
Depends on engine + usage. Rarely no risk; most of the time catastrophic. Severe end: RCE, full control of back-end, pivot to internal infrastructure. Even without full RCE: read access to sensitive data and arbitrary files.

## How it arises
User input concatenated into templates rather than passed as data. Static templates (placeholders for dynamic content) are generally NOT vulnerable:
- Safe: `$twig->render("Dear {first_name},", array("first_name" => $user.first_name))`
- Vulnerable: `$twig->render("Dear " . $_GET['name'])` -> `?name={{bad-stuff-here}}`
Causes: (1) accident (poor template design, like SQLi in bad prepared statements); (2) intentional (privileged users like content editors allowed to edit/submit custom templates by design) - huge risk if such an account is compromised.

## Detect
First approach: FUZZ the template by injecting special chars common in template expressions: `${{<%[%'"}}%\`. If an exception is raised, injected template syntax is potentially being interpreted. Two distinct contexts, each needs its own detection method; try both regardless of fuzzing result.

### Plaintext context
Most languages let you input content via HTML tags or native syntax rendered to HTML server-side. `render('Hello ' + username)` -> `Hello Carlos`. Often mistaken for simple XSS. Test with a math operation:
- `?username=${7*7}` -> `Hello 49` = server-side evaluation = good PoC.
Specific syntax varies by engine (see Identify).

### Code context
User input placed within a template expression (variable name):
- `engine.render("Hello {{"+greeting+"}}", data)` with `?greeting=data.username` -> `Hello Carlos`.
Easily missed (no obvious XSS, looks like a hashmap lookup). Test: first confirm no direct XSS by injecting HTML: `?greeting=data.username<tag>` (gives blank, encoded tags, or error). Then break out of the statement + inject HTML after: `?greeting=data.username}}<tag>`. If output renders `Hello Carlos<tag>` = SSTI present. If error/blank = wrong language syntax or not possible.

## Identify
Identify the engine. Many languages share HTML-safe syntax, so probing payloads are simple to craft.
- Invalid syntax often enough: the error message names the engine + sometimes version. `<%=foobar%>` -> ERB: ``(erb):1:in `<main>': undefined local variable or method `foobar' for main:Object (NameError)``.
- Else manually test language-specific payloads, process of elimination, decision tree of math operations.
- CAUTION: same payload can succeed in multiple languages. `{{7*'7'}}` -> `49` in Twig, `7777777` in Jinja2. Don't conclude from a single response.

## Prevention
- Best: don't allow users to modify/submit templates.
- Use a "logic-less" engine (Mustache) - separate logic from presentation.
- Sandbox user code with dangerous modules/functions removed (but sandboxing untrusted code is hard + bypass-prone).
- Defense in depth: lock-down Docker container for the template environment.
