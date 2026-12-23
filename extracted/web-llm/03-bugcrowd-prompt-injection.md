# Extraction: Bugcrowd - A guide to the hidden threat of prompt injection (bug-bounty, REAL cases)

- Vuln type / sub-variant: Prompt injection from the bug-hunter's perspective, direct vs indirect, with two real-world case studies: prompt injection -> AWS metadata theft, and indirect injection via a PDF upload.
- Target type: LLM-integrated web apps with tools/APIs, file ingestion (PDF/doc), and cloud backends.
- Recon signal: map the LLM attack surface - what the LLM can read (user input, files, pages, RAG) and what tools/APIs/functions it can call.
- Root cause: the LLM trusts ingested content and has agency/tools; attacker content becomes instructions and can reach cloud/internal resources.
- Exploitation (case studies):
  - Prompt injection -> AWS metadata theft: an LLM/agent with the ability to fetch URLs or run server-side requests is injected to request the cloud metadata endpoint (169.254.169.254), exfiltrating IAM credentials (the SSRF-via-LLM chain).
  - Indirect injection via PDF upload: a document the LLM summarizes contains hidden instructions; when processed, the LLM follows them (data exfil / tool misuse). The file is the untrusted carrier.
- Bypasses used: hiding instructions in documents/pages; abusing the LLM's fetch/tool capability as SSRF.
- Impact: cloud credential theft (AWS metadata), data exfiltration, tool/action abuse on behalf of a victim.
- Bounty: real engagements (illustrative; a growing, well-paying bounty surface).
- One-line lesson: treat the LLM like an SSRF-capable proxy - if it can fetch URLs or call tools, injected instructions can reach cloud metadata/internal services; and any file/page it ingests is an indirect-injection carrier. Map the surface, then test both direct and indirect delivery.
- Test checklist (from the post): enumerate inputs and tools; try direct jailbreak/instruction-override; try indirect via uploaded files/linked pages; test tool/API abuse (fetch internal URLs, call sensitive functions); check output handling (does LLM output reach a browser/DB unsanitized).
- Prevention: least-privilege tools, no raw cloud/internal reachability, sanitize output, isolate untrusted content, human approval for sensitive actions.
- Source: Bugcrowd, A guide to the hidden threat of prompt injection. https://www.bugcrowd.com/blog/a-guide-to-the-hidden-threat-of-prompt-injection/
