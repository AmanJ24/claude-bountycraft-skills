---
title: "Server-Side Template Injection vulnerability: what it is and how to prevent it"
author: Vaadata
url: https://www.vaadata.com/en/blog/server-side-template-injection-vulnerability-what-it-is-how-to-prevent-it/
date_published: 2021-12-29 (updated 2026-04-08)
date_scraped: 2026-11-28
platform: personal-blog
disclosed_report: none
bounty: not stated
vuln_class: ssti
---

<!-- Raw scraped text below (trimmed). Candidate #07. Consolidated detection/identify/prevent reference with a Tornado error example. -->

# Vaadata SSTI reference

SSTI = user data embedded directly in a template and interpreted by the engine, letting attackers inject arbitrary directives. Source: data is interpreted as dynamic data (code) instead of fixed data. Most often on sites offering advanced customization: wikis, blogs, marketing apps, CMS. A concrete case: an app that lets users manage EMAIL templates (base template + user-modifiable fields); if injected expressions get evaluated, it's vulnerable -> server takeover. Note: SSTI does NOT always lead to RCE (depends on usage, injection location); may allow file read, info leak, privesc; in rare cases not exploitable.

## Detect
Fuzz ALL data fields with special chars used by template engines: `${{<%[%'"}}@{%.#{<%=`
If an error is returned, potentially vulnerable; analyzing the error may reveal the engine. Example Tornado (Python) error from injecting `{{`:
```
Internal Server Error
... File ".../tornado/template.py", line 317, in __init__ ...
_tt_tmp = user.nickname{{ # <string>:1 ^ SyntaxError: invalid syntax
```
Two contexts:
- **Plaintext context:** send math formulas (syntax varies by engine): `{{7*7}}`, `${7*7}`, `${{7*7}}`, `<%= 7*7 %>`, `#{7*7}`. If response contains `49`, SSTI present.
- **Code context:** user input inserted into an evaluated expression; modify the parameter to generate an error.

## Identify
Key step for exploitation. Popular: Twig (PHP), Freemarker (Java), ERB (Ruby), Jinja (Python). Generating an error often identifies the engine; else proceed by elimination testing arithmetic in each engine's syntax and analyzing responses. Knowing the app's programming language narrows the candidate engines. PayloadsAllTheThings has per-engine payload lists. After identifying, read engine docs for available actions, enumerate accessible objects/functions, then try command execution / file read. FreeMarker RCE example: `${"freemarker.template.utility.Execute"?new()("id")}`

## Prevent
Best: never let users modify/create templates. When there's a business need:
- **Sanitization** - detect/remove malicious content (regex, allowlists of permitted expressions). Not 100% reliable; a config error leaves you vulnerable.
- **Sandboxing** - closed env with risky modules/features disabled. Hard to set up, bypassable by misconfiguration; cat-and-mouse.
- **Logic-less template** (Mustache) - no explicit control flow, all control is data-driven, impossible to embed app logic -> RCE no longer possible, greatly reduces risk.

Conclusion: the vast majority of SSTI found in web pentests leads to arbitrary code execution and server compromise. Do not overlook it.
