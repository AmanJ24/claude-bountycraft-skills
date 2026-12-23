# Web LLM attacks - sources

7 sources covering 15-20+ distinct techniques. Each has a structured note in `extracted/web-llm/`.
Paraphrased, never copied. Scraped 2026-12-24 via Firecrawl (no paywall bypass).

## References / methodology
1. PortSwigger Web Security Academy, Web LLM attacks (topic + 4-lab ladder). https://portswigger.net/web-security/llm-attacks - note 01
2. OWASP Gen AI Security Project, LLM01:2025 Prompt Injection. https://genai.owasp.org/llmrisk/llm01-prompt-injection/ - note 02
5. Promptfoo, OWASP Top 10 LLM Security Risks (2025) TLDR (full taxonomy + mitigation map). https://www.promptfoo.dev/blog/owasp-top-10-llms-tldr/ - note 05
7. HackTricks, AI Prompts (encyclopedic injection catalogue). https://hacktricks.wiki/en/AI/AI-Prompts.html - note 07

## Real-world / foundational research
3. Bugcrowd, A guide to the hidden threat of prompt injection (real cases: prompt injection -> AWS metadata IAM theft; indirect injection via PDF upload). https://www.bugcrowd.com/blog/a-guide-to-the-hidden-threat-of-prompt-injection/ - note 03
4. Usama Hanif, Web LLM attacks - PortSwigger labs walkthrough (eval map, isAccessibleForFree). https://medium.com/@muhammadosama0121/web-llm-attacks-1894ea4c542d - note 04
6. Johann Rehberger (Embrace The Red), AI Injections: Direct and Indirect Prompt Injections (foundational; credits Kai Greshake et al. arXiv 2302.12173). https://embracethered.com/blog/posts/2023/ai-injections-direct-and-indirect-prompt-injection-basics/ - note 06

## Standards / references cited within the sources
- OWASP Top 10 for LLM Applications 2025 (LLM01 Prompt Injection ... LLM10 Unbounded Consumption).
- Kai Greshake et al., "More than you've asked for: A Comprehensive Analysis of Novel Prompt Injection Threats" (arXiv 2302.12173).
- Tools: garak, PyRIT, promptmap, Promptfoo, Burp Suite.

## Not used (coverage saturated / video / overlap; listed for traceability)
- cdnetworks / matterai / flowhunt / cloudflare / trendai / equixly / honeyhive OWASP summaries (promptfoo covers the taxonomy); radiohackers; YouTube walkthroughs (video); medium @nagpanm / wanderication / t0rn4d0 / sultannurkorkusuz (overlap Usama's walkthrough).

## Paywalled / skipped
- None used were paywalled (Usama's walkthrough isAccessibleForFree). No hard paywall encountered this run.
