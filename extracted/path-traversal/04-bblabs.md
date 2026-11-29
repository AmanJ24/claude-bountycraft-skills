# Extracted: BBLabs LFI full exploitation
Source: 04-bblabs-lfi-full-exploitation.md | https://bblabs.es/en/academy/basico/lfi-explotacion-completa

- Vuln type / sub-variant: LFI end-to-end incl. phar deserialization + non-PHP stacks.
- Target type: `?file=/?page=/?view=/?include=/?template=` sinks; PHP + Java/Node/Python/Go.
- Recon signal: `root:x:0:0:` on `../../../../etc/passwd`.
- Root cause: path-shaped param -> include/read.
- Exploitation steps: filter-bypass table (double-dots `....//`, mixed `..././`, double-encode `%252e%252e%252f`, null-byte `%00.png`, force-absolute, UTF-8 overlong `..%c0%af`, path-truncation `/././.`x4096, wrappers for keyword filter); wrappers php://filter/data/expect/**phar:// deser** (file_exists/fopen/getimagesize on phar:// auto-deserializes -> `__destruct`/`__wakeup` RCE even read-only); log poisoning (Apache UA, **SSH auth.log** via PHP username), /proc/self/environ; avatar+include chain.
- Bypasses: double-encode = go-to WAF bypass (decodes once before regex); Node path-normalization desync (`//admin` bypasses `startsWith("/admin")`).
- Impact: read-only -> `.env`/`SECRET_KEY`/`.git/config` (non-PHP); PHP -> RCE (EUR2k-15k).
- Bounty: typical LFI->RCE EUR2k-10k; phar EUR5k-15k.
- Lesson: confirm->bypass(table)->escalate(php://filter source -> phar/log/environ/avatar). phar:// deser is the underrated read-only->RCE; test `//`,`\`,`%2f`,`%5c` on path-normalizing params.
