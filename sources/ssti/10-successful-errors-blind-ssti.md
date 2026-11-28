---
title: "Successful Errors: New Code Injection and SSTI Techniques (Error-Based + Boolean Error-Based Blind)"
author: vladko312 (SSTImap author)
url: https://github.com/vladko312/research_successful_errors
date_published: 2026-02-22 (whitepaper v1.1)
date_scraped: 2026-11-28
platform: other
disclosed_report: none
bounty: not stated (research)
vuln_class: ssti
---

<!-- Raw scraped text below (extracted from the GitHub whitepaper README; images/anchors stripped). Candidate #10. Two NOVEL blind-SSTI techniques (first new SSTI exploitation techniques since Kettle 2015) + universal detection payloads. -->

# Successful Errors: Error-Based + Boolean Error-Based Blind SSTI (vladko312, SSTImap)

Covers Code Injection + SSTI in six languages: Python, PHP, Java, Ruby, NodeJS, Elixir. Payloads are in SSTImap 1.3.0+.

## Context: what existed before
SSTI known since 2015 (Kettle). For 10 years the only exploitation techniques were:
- **Rendered** (result printed on the page) and **code-execution-fact** payloads.
- **Time-Based Blind** (add a shell `sleep`) - but requires guessing the OS-command syntax for an unknown engine, making blind detection hard.
- **Polyglot detection** (Hildebrand 2023) - detect multiple engines in one request, but only for simple injection contexts.
Most payloads render the result directly OR only prove code execution, discarding the OUTPUT. This research adds two techniques to GET the output from blind injections, and universal detection that doesn't need to guess the language.

## Technique 1: Error-Based SSTI
Idea (borrowed from Error-Based SQLi, e.g. `CONVERT(INT,...)`): trigger an error whose message REFLECTS user-supplied data, so you read the injected code's output from the error text even when the result isn't rendered. Constraint: injection usually only allows EXPRESSIONS (operators, literals, function calls), not statements that raise custom errors. So find built-in errors that reflect an arbitrary-length string.

Per-language reflecting-error payloads (`OUTPUT` = expression whose value you want to read):
- **Python:** `getattr("", OUTPUT)` (accessing a nonexistent attribute reflects the full string; `int(str)` truncates at 199 chars). Jinja2: `{{ cycler.__init__.__globals__.__builtins__.getattr("", OUTPUT) }}`; also `{% include OUTPUT %}` -> TemplateNotFound error.
- **PHP:** `call_user_func(OUTPUT)` (fatal error, interrupts rendering, reflects on page; `OUTPUT()` and `fopen(OUTPUT,"r")`/`include(OUTPUT)` work in fewer engines or only raise Warnings that may render where you can't see them). For full command output use `shell_exec()` not `system()` (system returns only the first line). Twig (old): `{{_self.env.registerUndefinedFilterCallback("shell_exec")}}{%set OUTPUT=_self.env.getFilter("ls -la")%}`; newer Twig uses the `|map` filter.
- Also covers Java-based engines, Ruby, NodeJS, Elixir.

### Generic detection (verbose-error reflection, language-agnostic)
Payload to trigger an error in ANY language: `(1/0).zxy.zxy` (division by zero fails in most; `.zxy.zxy` attribute access on the result forces evaluation and fails where `1/0` returns NaN like JS). Earlier attempt `(1/0)+zxy()` caused syntax errors in some PHP engines. Detect the language from the typical error text / keywords.

### Payload development notes
- Reflecting errors come from: nonexistent files/modules, unusual interactions with `null`/`undefined`, nonexistent functions/classes/attributes. SYNTAX errors give NOTHING (they interrupt parsing before your code runs).
- Ensure long/multiline text isn't truncated.
- Add an invalid prefix (e.g. `Y:/A:/`) so a valid-looking output still triggers an error.

## Technique 2: Boolean Error-Based Blind SSTI
When verbose errors are DISABLED (most modern apps), you can't read the message, but you can still detect WHETHER an error occurred. Adapt Error-Based Blind SQLi (`CASE WHEN 1=1 THEN 1 ELSE json('') END`): conditionally trigger an error in ONE branch only, extracting the target value one boolean at a time. Avoid language constructs / ternary operators (unsupported by many engines); trigger the error in the FALSE case (so unrelated errors don't cause false positives). A Freemarker payload by Nicolas Verdier is a prior example of this shape.

### Error detection (automation)
Compare each response to a baseline "regular response" (built with NUMERIC payloads to avoid syntax errors; discard the first request). Use TWO pairs of near-identical payloads (minimal diff within a pair avoids WAF/proxy false positives; two pairs mitigate random external errors). Parameters compared for stability (stable = identical or within 5% of average): HTTP code, response time, encoding, length in bytes, length in chars, word count, line count, header count, cookie count, redirect count, final URL, Content-Type, Server header.

## Why this matters for the skill
- Extends BLIND SSTI beyond time-based: you can exfiltrate output (Error-Based) or boolean-extract it (Boolean Error-Based Blind) without the result ever rendering.
- Universal detection (`(1/0).zxy.zxy`) finds blind code/template injection WITHOUT first guessing the language/engine.
- Tooling: SSTImap (open source) implements all of this; "extra" modules repo has the more specific payloads. Related CVEs cited: Twig CVE-2022-23614 (sandbox bypass via `|sort`/`|map` filter calling a PHP function), JSONPath-Plus CVE-2025-1302, expr-eval CVE-2025-13204, Dust.JS (eval in `if` condition).
