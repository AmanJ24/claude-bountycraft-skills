# Prevention, tooling, CVEs, and reporting

Distilled from notes 01, 03, 04, 06, 13. Paraphrased.

## Prevention hierarchy (strongest first)
1. **Don't deserialize untrusted data at all** - the only truly safe position. Use a format that cannot encode arbitrary classes: JSON (without `@class`/`$type`/polymorphic typing), Protocol Buffers, MessagePack, CBOR, FlatBuffers. Parse into FIXED, known types - never "generic object."
2. **If a native format is required, integrity-protect it:** HMAC-sign the blob with a server-held key; VERIFY before invoking any deserialization. This only ensures the bytes came from your own code - it does NOT make deserialization safe, and a key leak (ASP.NET machineKey, Rails `secret_key_base`) makes it trivial RCE (ViewState/Instagram).
3. **Type allowlist at the deserializer:**
   - Java: `ObjectInputFilter` global or per-stream `ois.setObjectInputFilter(...)` (JEP 290) - allowlist expected classes.
   - .NET: abandon `BinaryFormatter`; a `SerializationBinder` is the documented mitigation but MS says it cannot be made secure.
   - Python: subclass `pickle.Unpickler`, override `find_class(module,name)` to raise on anything not allowlisted (or PickleBall per-library policies).
   - Ruby: no built-in Marshal filter - wrap it (Trail of Bits `Marshal.safe_load`).
   - PHP: `unserialize($d,['allowed_classes'=>['X']])` (7.0+) restricts instantiation but allowed classes' `__wakeup`/`__destruct` still run.
4. **Isolate the deserializer** - separate process/container/sandbox, no network egress, least privilege.
Also: keep gadget libraries patched (defense-in-depth, not a fix); monitor (URLDNS/gadget-class strings via Snort/YARA, note 04); never disable ViewState MAC; rotate leaked keys immediately.

## Tooling
- Payload generators: **ysoserial** (Java ~30 chains), **ysoserial.net** (.NET ~15, incl. XAML), **phpggc** (PHP curated POP chains), **marshalsec** (Java non-JDK formats), **Fickling** (Python pickle decompiler/constructor).
- Detection: **URLDNS**/**JRMPClient** (Java blind), **GadgetProbe** (DNS classpath fingerprint), **Burp Java Deserialization Scanner**, **Gadget Inspector**/JOOGIE (static gadget discovery), **HeySerial**/CheckYoself (Snort/YARA rule gen), TrailOfBits Semgrep rules.
- Practice: PortSwigger labs (10), NickstaDB DeserLab (Java).

## CVE corpus (fingerprint product/version -> known PoC)
- Java: 2015 Commons-Collections wave (WebLogic/WebSphere/JBoss/Jenkins/OpenNMS, FoxGlove), CVE-2016-9299 (Jenkins), CVE-2017-* (JMS/JNDI), CVE-2020-10189 (ManageEngine), CVE-2021-42321 (Exchange), CVE-2022-1471 (SnakeYAML), Log4Shell CVE-2021-44228 (JNDI, stage-2 serialized classes).
- PHP: CVE-2019-6340 (Drupal POP), CVE-2020-15148 (Yii2 phpggc Yii2/RCE2).
- Python: CVE-2017-5941 (node-serialize... actually Node), CVE-2025-32444 (vLLM pickle, CVSS 10).
- .NET: CVE-2019-18935 (Telerik), CVE-2019-18211 (C1 CMS SOAP), CVE-2025-53770 (SharePoint ViewState ToolShell).
- Ruby: CVE-2013-3221 (Rails cookie Marshal), CVE-2019-5420 (Rails 5.2 Marshal).

## Reporting
1. **Format + tier + channel:** the serialized blob, where it's deserialized, and whether you tampered (logic abuse), injected an object, or ran a gadget chain - with the exact request.
2. **Minimal safe proof:** a URLDNS/Collaborator DNS callback to confirm deserialization; an attribute flip demonstrating privesc; or `id`/`whoami` via a gadget on a sanctioned host. NOT a reverse shell, data exfiltration, DoS, or lateral movement - note the cascade (Instagram) without exercising it.
3. **Escalation + blast radius:** RCE as which user; what a leaked key unlocks (all signed cookies/ViewState); what the chain reaches. Name language/format/gadget + framework version.
4. **Fix:** don't deserialize untrusted data (JSON/Protobuf into fixed types); else HMAC-sign-and-verify-before-deserializing with a PROTECTED key + type allowlist (JEP 290 / find_class / allowed_classes) + isolation; abandon BinaryFormatter; rotate leaked keys.

## Disclosure note
"Confirming" deserialization RCE runs code on production - the highest-impact web bug, and one RCE often cascades to full key/infrastructure compromise (Instagram). Stay in an authorized, in-scope program; use the smallest proof (DNS callback or bounded command); never pivot, read real data, or drop a shell outside an explicit engagement (see `../../CLAUDE.md`).
