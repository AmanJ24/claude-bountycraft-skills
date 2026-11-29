# Extracted: PayloadsAllTheThings Insecure Deserialization
Source: 02-payloadsallthethings.md | https://swisskyrepo.github.io/PayloadsAllTheThings/Insecure%20Deserialization/

- Vuln type / sub-variant: format identification + POP gadget definition + per-language tool index.
- Target type: Java/PHP/Ruby/Python/.NET serialized blobs.
- Recon signal (THE magic-byte table): Java `AC ED`/`rO`; PHP `4F 3A`=`O:`/`Tz` (prefixes O:/a:/s:/i:/b:); Python pickle `80 04 95`/`gASV` (opcodes `(lp0`); Ruby Marshal `04 08`/`BAgK`; .NET ViewState `FF 01`/`/w`; .NET BinaryFormatter `00 01 00 00 00 FF FF FF FF`/`AAEAAAD`.
- Root cause: deserialization of untrusted data.
- Exploitation steps: identify format -> pick per-lang tool (Java ysoserial/marshalsec, PHP phpggc, Ruby universal gadget, Python pickle/PyYAML, .NET ysoserial.net) -> POP gadget chain.
- Bypasses: n/a.
- Impact: RCE.
- Bounty: n/a (reference). Cites Instagram Million Dollar Bug, DeserLab (NickstaDB) for practice.
- Lesson: FIRST STEP = fingerprint the serialized format by magic bytes (base64-decode and check the header). POP (Property-Oriented Programming) gadget = a class that can be serialized, has accessible properties, implements a vulnerable magic method, and reaches other callable classes.
