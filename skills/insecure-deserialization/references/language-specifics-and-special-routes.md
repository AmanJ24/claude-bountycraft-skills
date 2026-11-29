# Language specifics and special routes

Distilled from notes 01, 03, 04, 13. Paraphrased. Per-language exploitation detail plus PHAR, ViewState, and leaked-key routes.

## Java
`ObjectInputStream.readObject()` reconstructs ANY `Serializable` class on the classpath; NO type filter; the `(ExpectedType)` cast happens AFTER the object graph is built and side effects fired. Entry ramp = a class's private `readObject`. Sinks beyond readObject: `XMLDecoder` (pure XML RCE via `<object class=...>`), `XStream.fromXML`, SnakeYAML `Yaml.load` (`!!javax...`/ScriptEngine, CVE-2022-1471), Jackson polymorphic (`enableDefaultTyping`/`@JsonTypeInfo`). Tools: ysoserial, marshalsec, GadgetProbe. Fix: JEP 290 `ObjectInputFilter` allowlist.

## PHP
`unserialize()` + POP chains through `__destruct`/`__wakeup`/`__toString`/`__call`. Minimal (Sonar): a destructor writing `$this->content` to `$this->filename` -> `filename="shell.php"`, `content="<?php system($_GET[0]); ?>"` -> webshell at request end. `__call` -> `call_user_func_array($this->callback,$this->args)`. Disclosed POP RCE: PrestaShop, Drupal (CVE-2019-6340), Joomla, Magento, WordPress, phpBB, SuiteCRM. `unserialize($d,['allowed_classes'=>['X']])` restricts instantiation but allowed classes' `__wakeup`/`__destruct` still fire.

### PHAR deserialization (no explicit unserialize())
`phar://` wrapper: a PHAR manifest contains SERIALIZED metadata; ANY filesystem operation on a `phar://` stream implicitly deserializes it. Guarded methods (`include`/`fopen`) may be protected, but softer ones (`file_exists`, `getimagesize`, `md5_file`, `file_get_contents`) often aren't. Upload a PHAR disguised as a JPG (polyglot: `<?php __HALT_COMPILER();` manifest + image header) to bypass validation - the extension isn't checked when reading a stream. Force a filesystem op on `phar://.../x.jpg` -> `__wakeup()`/`__destruct()` fire -> kick off a gadget chain. (Top-10 web hacking techniques 2018.)

## Python
`pickle.loads()` runs a stack VM; the `REDUCE` opcode calls a `(callable, args)` tuple. `__reduce__` returning `(os.system, ("id",))` -> runs on load. No sandbox. Huge surface in ML pipelines: `torch.load`, `joblib`, `numpy.load(allow_pickle=True)`, HuggingFace model files (CVE-2025-32444 vLLM CVSS 10). picklescan is a fragile blocklist (bypasses exist). `yaml.load` without `SafeLoader` instantiates Python objects. Fickling decompiles/constructs pickles. Fix: subclass `Unpickler`, override `find_class` to allowlist.

## .NET
Dangerous formatters: BinaryFormatter, SoapFormatter, LosFormatter, ObjectStateFormatter, NetDataContractSerializer, Json.NET with `TypeNameHandling`. ysoserial.net; XAML `ObjectDataProvider` = universal gadget.
### ASP.NET ViewState
Base64 `__VIEWSTATE` hidden field, deserialized by `ObjectStateFormatter`, protected by `<machineKey>` HMAC + encryption. LEAK or brute-force of `machineKey` -> unauthenticated RCE; ysoserial.net `TextFormattingRunProperties` is the canonical payload (viewgen tool signs/encrypts with the known key). SharePoint ToolShell CVE-2025-53770 (4,600+ attempts, 300+ orgs, July 2025); APT41 campaigns. Fix: rotate machine keys, enable MAC validation, never disable ViewState MAC.

## Ruby
`Marshal.load` = a decade of universal gadgets (Jahnke 2018, Bowling 2021/2022; patched Ruby 3.2, nearly-broken again 3.4). Marshal lurks in Rails signed cookies (pre-5.0), cache stores (`:marshal`), Resque/Sidekiq jobs. `YAML.load` (pre-Psych-4), `Oj.load` default, `JSON.parse(create_additions:true)` also unsafe. No built-in Marshal filter (wrap it).

## Node.js
`node-serialize` serializes functions as `_$$ND_FUNC$$_function(){...}` strings and `eval`s them on deserialize; a trailing `()` IIFE = immediate RCE (CVE-2017-5941): `{rce:"_$$ND_FUNC$$_function(){require('child_process').exec('id')}()"}`. funcster, serialize-javascript similar. Prototype-pollution adjacency.

## Leaked-signing-key route (cross-language, note 13)
A signed serialized blob (Rails cookie, ASP.NET ViewState, JWT) is safe ONLY while the key is secret. HMAC/signature proves provenance, not safety. Hunt for the key: hardcoded in an open-source base the app is built on (Instagram: `secret_token` in the public sensu-admin repo), committed to git, a default, or brute-forceable. With the key you FORGE a validly-signed Marshal/ViewState payload -> the deserialization sink runs it -> RCE. Always check: is `secret_key_base`/`secret_token`/`machineKey`/`SECRET_KEY` derivable from public code or config leaks?
