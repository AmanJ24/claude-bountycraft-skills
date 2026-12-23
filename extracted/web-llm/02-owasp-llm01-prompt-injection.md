# Extraction: OWASP GenAI - LLM01:2025 Prompt Injection

- Vuln type / sub-variant: The canonical definition of prompt injection: user prompts (or ingested content) alter the LLM's behavior/output. Types: direct (user input changes behavior, incl. jailbreak) and indirect (external content the LLM ingests carries instructions). Also multimodal injection (payloads in images/audio).
- Target type: Any LLM-integrated app; the #1 OWASP LLM risk.
- Recon signal: an LLM that consumes user text and/or external data (files, pages, emails, RAG docs).
- Root cause: LLMs cannot reliably separate trusted instructions from untrusted data; both are tokens in one context, so injected content can override the system prompt.
- Exploitation (example scenarios from OWASP): direct injection to ignore guidelines and reveal the system prompt or call unintended functions; indirect injection via a web page / document that instructs the LLM; payload in an image (multimodal); using injection to exfiltrate data or trigger tool actions.
- Bypasses used: jailbreak phrasing, obfuscation/encoding, role-play, fake system markers.
- Impact: disclosure of sensitive/system-prompt data, unauthorized function/tool invocation, content manipulation, downstream exploitation.
- Bounty: n/a (reference).
- One-line lesson: prompt injection is the LLM equivalent of "untrusted data treated as instructions"; it has direct and indirect forms, and no prompt-level instruction reliably prevents it.
- Prevention (OWASP): constrain model behavior with explicit system instructions about role/limits; enforce least-privilege and human-in-the-loop for high-impact actions; validate/segregate untrusted content; validate output format; adversarially test; treat it as a defense-in-depth problem, not a single fix.
- Source: OWASP Gen AI Security Project, LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/
