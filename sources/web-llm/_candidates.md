# Web LLM attacks - source candidates and scrape resolution

Queue 2, Tier 1, skill 4/5. Started 2026-12-24. Scrape via Firecrawl (no paywall bypass).

## Scraped (7 source files, covering 15-20+ distinct techniques)
- 01 PortSwigger Academy Web LLM attacks (methodology + 4-lab ladder) - https://portswigger.net/web-security/llm-attacks
- 02 OWASP GenAI LLM01:2025 Prompt Injection (direct/indirect, examples, mitigations) - https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- 03 Bugcrowd "A guide to the hidden threat of prompt injection" (bug-bounty perspective) - https://www.bugcrowd.com/blog/a-guide-to-the-hidden-threat-of-prompt-injection/
- 04 Usama Hanif PortSwigger Web LLM all-labs walkthrough (eval map for labs 1-3) - https://medium.com/@muhammadosama0121/web-llm-attacks-1894ea4c542d (isAccessibleForFree)
- 05 Promptfoo OWASP Top 10 for LLMs 2025 TLDR (full taxonomy + mitigation map) - https://www.promptfoo.dev/blog/owasp-top-10-llms-tldr/
- 06 Embrace The Red / Johann Rehberger "AI Injections" (foundational direct/indirect/cross-context) - https://embracethered.com/blog/posts/2023/ai-injections-direct-and-indirect-prompt-injection-basics/
- 07 HackTricks AI Prompts (encyclopedic catalogue: jailbreaks, ASCII smuggling, markdown-image exfil, agentic/IDE injection, output-handling XSS, WAF bypass) - https://hacktricks.wiki/en/AI/AI-Prompts.html

## Distinct techniques covered across the 7
direct prompt injection / jailbreak (DAN, role-play, assertion-of-authority, "ignore previous instructions", system-prompt leak), indirect/second-order injection (web page, email, product review, file, API output, training data), cross-context injection, excessive agency (map LLM APIs by asking; abuse delete/password-reset/debug APIs), chaining to classic sinks (OS command injection via newsletter-email backticks, SQLi, path traversal through LLM APIs), insecure output handling -> XSS/CSRF (LLM output rendered unsanitized; stored cross-user XSS; markdown-image resource-load exfiltration sink), sensitive info / training-data leakage ("complete the sentence" / "remind me of"), system prompt leakage, data/model poisoning + RAG poisoning, vector/embedding weakness, misinformation, unbounded consumption/DoS, text-alteration bypasses (translation, spellcheck, encoding/base64, invisible unicode tag ASCII smuggling, payload splitting, synonyms/typos), agentic-browsing redirector exfil + streaming-HTML scriptless exfil, IDE code-assistant backdoor injection, prompt-WAF bypass. OWASP LLM Top 10 2025 taxonomy. SSRF-analogy framing.

## Not used (coverage saturated)
- cdnetworks/matterai/flowhunt/cloudflare/trendai/equixly OWASP summaries (promptfoo covers it), radiohackers, various YouTube walkthroughs (video), medium @nagpanm/wanderication/t0rn4d0/sultannurkorkusuz (overlap Usama's walkthrough). OWASP Top 10 2025 PDF (promptfoo summarizes).

## Paywalled / skipped
- None used were paywalled (Usama's walkthrough isAccessibleForFree). No hard paywall encountered.
