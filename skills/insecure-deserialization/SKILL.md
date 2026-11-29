---
name: insecure-deserialization
description: Use when an application deserializes user-controllable data - a session cookie or token, a hidden form field (ASP.NET __VIEWSTATE), an API/SOAP body, a cache entry, a message-queue job, or any base64 blob that round-trips through the app. Covers recognizing serialized formats by magic bytes (Java AC ED / rO0, PHP O:, Python pickle 80 04 / gASV, .NET ViewState & BinaryFormatter AAEAAAD, Ruby Marshal 04 08, Node), tampering with object attributes and PHP type juggling for auth bypass / privilege escalation, injecting arbitrary object types, driving magic-method hooks (PHP __wakeup/__destruct, Java readObject, Python __reduce__, .NET callbacks, Ruby marshal_load), exploiting with pre-built gadget chains (ysoserial Java, phpggc PHP, ysoserial.net .NET) and tracing custom POP chains from source, PHAR deserialization without an explicit unserialize(), ASP.NET ViewState via leaked machineKey, leaked-signing-key cookie RCE (Rails secret_key_base), blind detection (URLDNS / JRMPClient / GadgetProbe), prevention, and reporting. Research/methodology only: it does not send requests to live targets.
---

# Insecure Deserialization

Synthesized from ~15 writeups and references (the PortSwigger exploiting-deserialization page and its 10 labs, PayloadsAllTheThings, the encyclopedic chs.us guide, Google/Mandiant's hunting methodology, RedTeam Pentesting's worked Yii2 PHP gadget-chain hunt (CVE-2020-15148), and Wesley Wineberg's Instagram Ruby/Rails Marshal-cookie RCE). Every pattern traces to `sources.md`. The dominant impact is remote code execution, frequently unauthenticated and pre-patch (Exchange, SharePoint ToolShell, Telerik, ManageEngine, the 2015 Commons-Collections wave).

**The one idea:** a native serialization format is not data - it is a set of INSTRUCTIONS for rebuilding an object graph, including which classes to instantiate and which constructors/magic-methods/callbacks to run along the way. When an app deserializes bytes you control, you don't inject code; you supply DATA that the app's own existing code (the "gadget chain") carries from a magic method invoked during deserialization into a dangerous sink. Three questions decide the attack: (1) **What format is it?** Fingerprint by magic bytes. (2) **Can simple tampering win?** Flip an attribute (`isAdmin`), change a type (PHP `0 == "str"`), or redirect a file path the app operates on - logic abuse, no gadget needed. (3) **Do I need code execution?** Then inject an arbitrary object whose magic method is dangerous, or run a gadget chain - pre-built (ysoserial/phpggc) blackbox, documented, or custom-traced from source. Detect blind with URLDNS/JRMPClient.

**Scope rule:** methodology and guidance only. It does not fire requests at live targets. "Confirming" deserialization RCE means running code on someone's server - the highest-impact web bug. Prove it with the smallest safe payload (a URLDNS/Collaborator DNS callback, an `id`/`whoami` via a sanctioned test host, a bounded file read), never a reverse shell, data destruction, or lateral movement outside an explicit engagement (see `../../CLAUDE.md`). Many disclosed cases (Instagram) show a single RCE cascading to full key/infrastructure compromise - stop at proof.

**Scope boundary:** this skill is deserialization of serialized OBJECTS. **XXE** (deserializing XML entities) is the `xxe` skill, though XMLDecoder/SnakeYAML/`phar://`-via-XXE straddle both. **JWT** algorithm/key confusion is signed-token tampering, adjacent (cross-ref future skill). **Prototype pollution** (JS object property injection) and SSTI are separate classes. **SQL/command injection** reached via a deserialized value are those skills' sinks. Log4Shell-style JNDI injection is adjacent (its stage-2 loads serialized Java classes).

## 1. Recognize it

Deserialization is any place the app turns bytes back into an object. The tells: a cookie/param/hidden-field that base64-decodes to a recognizable serialized header; a value that must round-trip (you send it, it comes back unchanged); Burp Scanner flagging a serialized object; a framework whose session/cache uses native serialization.

Format fingerprints (magic bytes - base64-decode first; full table in `references/identifying-and-formats.md`):
- **Java:** `AC ED 00 05` hex / `rO0AB` base64.
- **PHP:** `O:<n>:"Class":<n>:{...}` (also `a:`/`s:`/`i:`/`b:`); raw `4F 3A` / `Tz`.
- **Python pickle:** `80 04`/`80 05` (PROTO opcode) / `gASV`; text opcodes `(lp0`.
- **.NET:** ViewState base64 `/wEP`,`/wEX`,`/wET`; BinaryFormatter `00 01 00 00 00 FF FF FF FF` / `AAEAAAD`.
- **Ruby Marshal:** `04 08` / `BAgK`.
- **Node:** `node-serialize` `_$$ND_FUNC$$_` markers.

## 2. Where it hides

Any sink that reconstructs objects from user-influenced bytes. Full grep list in `references/identifying-and-formats.md`.
- **Session cookies / auth tokens** (PHP `unserialize($_COOKIE)`, Rails Marshal cookie, ASP.NET `__VIEWSTATE`).
- **Hidden form fields, API/SOAP bodies, params** that carry a serialized blob (content-negotiated XML/binary).
- **Cache entries / message-queue jobs** (Rails `:marshal` cache, Resque/Sidekiq, Python pickle-in-Redis, ML model files `torch.load`).
- **File uploads processed as objects** (PHAR via `phar://` on any filesystem op; office/model files).
- Sink functions: PHP `unserialize`/`phar://`/`yaml_parse`; Java `readObject`/`XMLDecoder`/`XStream.fromXML`/SnakeYAML `Yaml.load`/Jackson `enableDefaultTyping`; Python `pickle.loads`/`torch.load`/`numpy.load(allow_pickle=True)`/`yaml.load`; .NET `BinaryFormatter`/`LosFormatter`/`ObjectStateFormatter`/Json.NET `TypeNameHandling`; Ruby `Marshal.load`/`YAML.load`/`Oj.load`; Node `node-serialize`.

## 3. Test methodology

Identify -> decide the tier (tamper / inject object / gadget chain) -> prove safely.

1. **Identify** (§1): fingerprint the format; confirm you control it and it round-trips. If no serialized blob is obvious, consider PHAR (any filesystem op on `phar://` deserializes metadata) and content-type pivots.
2. **Tier 1 - tamper for logic abuse** (note 01): decode, flip an attribute (`isAdmin b:0`->`b:1`) -> privesc; change a data TYPE (PHP loose `==`: set a password field to int `0`, which `== "non-numeric-string"` is true on PHP 7.x) -> auth bypass; set a path the app operates on (`image_location`) -> arbitrary file op. Update type labels + length indicators or the object corrupts. See `references/object-tampering-and-type-juggling.md`.
3. **Tier 2 - inject an arbitrary object** (note 01): deserialization doesn't check the class. Supply a serialized object of any available class whose deserialization magic method (`__wakeup`/`__destruct`/`readObject`/`__reduce__`) does something dangerous with controllable attributes.
4. **Tier 3 - gadget chain to RCE** (notes 01, 03, 06): detect blind first with **URLDNS** (any Java version, DNS to Collaborator) or **JRMPClient** (TCP, firewalled-DNS case). Then pre-built: `ysoserial <Chain> "<cmd>"` (pick by suspected library/JDK), `phpggc <Chain> <cmd>`, ysoserial.net. If no tool fits, adapt a documented chain, or trace a CUSTOM one from source (kick-off magic method -> follow calls on controllable fields -> dangerous sink; Yii2 `__destruct`->`call_user_func`->`eval`). See `references/gadget-chains-prebuilt-and-custom.md`.
5. **Special routes** (notes 03, 13): PHAR (upload a JPG-polyglot PHAR, force a filesystem op on `phar://` -> `__wakeup`/`__destruct` kick-off); ASP.NET ViewState with a leaked/brute `machineKey` (ysoserial.net `TextFormattingRunProperties`); leaked signing key (Rails `secret_key_base`/`secret_token` hardcoded in an open-source base) -> forge a signed Marshal cookie -> RCE. See `references/language-specifics-and-special-routes.md`.

## 4. Known bypass / evasion patterns

Summary; full list in the references.
- **No obvious `unserialize()` -> PHAR:** softer filesystem methods (`file_exists`, `getimagesize`) on a `phar://` stream still deserialize the manifest; bypass upload validation with a PHAR/JPG polyglot (extension unchecked when reading a stream).
- **Signed/encrypted blob -> find the key:** HMAC/encryption only proves provenance. Hunt for a leaked/default/brute-forceable key (Rails `secret_key_base`, ASP.NET `machineKey`, Django `SECRET_KEY`) in public repos, base images, or config leaks; then the signed-cookie/ViewState becomes trivial RCE.
- **Type allowlist / patched gadget:** the vuln is deserializing untrusted data, not one gadget - a different chain, a non-JDK format (Jackson/XStream/Kryo via marshalsec), SnakeYAML `!!javax`, or a memory-corruption vector may still work. `allowed_classes` in PHP still runs `__wakeup`/`__destruct` on allowed classes.
- **JSON/YAML that looks safe:** polymorphic typing (Jackson `enableDefaultTyping`, Json.NET `TypeNameHandling`, `yaml.load` without SafeLoader, `JSON.parse(create_additions:true)`) instantiates arbitrary types -> gadget.
- **Binary editing hard -> script it:** write code in the target language to build+serialize (easy for PHP/Ruby string formats; Hackvertor for Java binary offsets).

## 5. Common false positives

- **A base64 blob that isn't serialized** (a JWT, an encrypted token, a protobuf) - confirm the magic bytes before claiming deserialization.
- **Tampering that throws an error** - a corrupted object (wrong length indicator) just fails to deserialize; that's not exploitation. Keep it a VALID object.
- **A gadget library on the classpath is not itself the vuln** - you still need an actual deserialization of untrusted data (PortSwigger's explicit note). Conversely, no known gadget != safe (custom chains / memory corruption).
- **URLDNS fires but no RCE** - detection only proves deserialization occurs; it does not mean a working RCE chain exists for that classpath.
- **PHP 8 type juggling:** `0 == "Example string"` is `false` on PHP 8 (fixed) - the integer-0 auth-bypass needs PHP 7.x; `5 == "5 of x"` still works.
- **XML/entity "deserialization"** is XXE (different skill) unless it's XMLDecoder/SnakeYAML object instantiation.

## 6. Reporting

Lead with proven impact, smallest safe PoC first. Full guidance in `references/prevention-tooling-and-reporting.md`.
- Show the **format + tier**: the serialized blob and where it's deserialized; whether you tampered (logic abuse), injected an object, or ran a gadget chain, with the exact request.
- Prove with the least-damaging payload: a URLDNS/Collaborator DNS callback to confirm deserialization, an attribute flip demonstrating privesc, or `id`/`whoami` via a gadget on a sanctioned host - not a reverse shell or data exfiltration. Note the impact cascade without exercising it.
- State the **escalation + blast radius**: RCE as which user, what a leaked key unlocks (all signed cookies/ViewState), what the chain reaches. Name the language/format/gadget and framework version so triage can reproduce.
- Give the precise fix: don't deserialize untrusted data (use JSON/Protobuf parsed into fixed types); if unavoidable, HMAC-sign-and-verify-before-deserializing with a protected key, plus a type allowlist (Java JEP 290 `ObjectInputFilter`, Python `Unpickler.find_class`, PHP `allowed_classes`), and isolate the deserializer. Abandon `BinaryFormatter`; rotate leaked keys.

## 7. Sources

See `sources.md` for the full list (~15 writeups/references, with the extracted-note links).
