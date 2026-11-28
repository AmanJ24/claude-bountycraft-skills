# Kettle: Server-Side Template Injection (the foundational methodology)

- **Vuln type / sub-variant:** SSTI across engines; plaintext context + code context; sandbox escape (Smarty, Twig); unsandboxed RCE (Smarty, Mako, FreeMarker, Velocity, Jade/Pug); stored SSTI chained with XSS/CSRF.
- **Target type:** marketing email templates, wikis, blogs, CMS (Alfresco, XWiki), CodePen (user templates by design), any field concatenated into a template.
- **Recon signal:** XSS presence is a CUE for deeper SSTI probing; `{{7*7}}`->49; `{{self}}` leaking a template object name; in code context, break out with `}}` then inject a tag.
- **Root cause:** user input concatenated into the template SOURCE (not passed as a data variable), so native template syntax is evaluated server-side. Template engines are server-side sandboxes; allowing user-edited templates exposes engine internals.
- **Exploitation steps:**
  1. Detect (two contexts): plaintext -> math payload `${7*7}`; code -> `username}}<tag>` breakout.
  2. Identify engine: invalid syntax -> self-identifying error; else decision tree (`{{7*'7'}}` -> 49 Twig / 7777777 Jinja2).
  3. Exploit: Read docs (syntax, Security section, builtins, plugins) -> Explore (self/namespace object, bruteforce var names, developer objects) -> Attack (review each function).
- **Bypasses used:** Twig sandbox: `_self.displayBlock` calls any method on a `Twig_TemplateInterface` object (checkMethodAllowed returns true); Smarty secure mode: static-method calls (`Smarty_Internal_Write_File::writeFile`, `self::clearConfig`); Jade word-blocklist: split tokens across lines.
- **Impact:** RCE (FreeMarker `Execute?new()`, Velocity `$class.inspect(...).getRuntime().exec`, Smarty `{php}`, Mako `os.popen`, Jade `child_process.exec`), arbitrary file read/write (Smarty getStreamVariable/writeFile), RFI (Twig setCache), SSRF/info-disclosure/privesc (XWiki `$xwiki.getURLContent`, `$doc.save` as passing admin).
- **Bounty:** not stated (research; RCE zerodays in Alfresco, XWiki).
- **Lesson / pattern:** SSTI is "server-side code execution inside a sandbox"; the XSS is only a symptom. Read -> Explore -> Attack. A sandbox is only as strong as the reachability of what it ALLOWS.
- **Source:**
  - Title: Server-Side Template Injection (research + BH US-15 whitepaper)
  - Author: James Kettle (PortSwigger)
  - URL: https://portswigger.net/research/server-side-template-injection
  - Date: 2015-08-05 (updated 2025)
  - Disclosed report: none (Alfresco/XWiki zerodays)
  - Raw file: `sources/ssti/01-portswigger-research-kettle.md`
