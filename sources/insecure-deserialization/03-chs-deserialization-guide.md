# chs.us - Insecure Deserialization to RCE (comprehensive guide)
Source: https://chs.us/guides/deserialization/
Scraped: 2026-11-29

## Fundamentals
Native serialization formats are not just data - they are INSTRUCTIONS for rebuilding arbitrary objects (which classes to instantiate, which constructors/magic methods/callbacks to run). The vuln is in DATA, not code; the sink (readObject/unserialize/pickle.loads/Marshal.load/BinaryFormatter) deserializes untrusted bytes.
Three impact classes: RCE (gadget chain -> Runtime.exec/os.system/eval/system), Object Injection/Logic Abuse (unexpected object type alters control flow, writes files, SQLi), DoS (recursive graphs, billion-laughs, hash collision).

## Sink functions by language (grep targets)
- Java: `ObjectInputStream.readObject()`, `XMLDecoder.readObject()`, `XStream.fromXML()`, SnakeYAML `Yaml.load()`, Jackson `ObjectMapper` with `enableDefaultTyping()`, `Kryo.readObject()`, Hessian/Castor/Burlap.
- PHP: `unserialize()`, `phar://` wrapper (file ops trigger), `yaml_parse()`, Laminas/Zend_Serializer, Symfony Serializer XML.
- Python: `pickle.loads/load`, `cPickle`, `joblib.load`, `torch.load`, `numpy.load(allow_pickle=True)`, `yaml.load` (unsafe), `shelve`, `dill.loads`, `marshal.loads`, `jsonpickle.decode`.
- .NET: `BinaryFormatter.Deserialize`, `SoapFormatter`, `LosFormatter`, `ObjectStateFormatter`, `NetDataContractSerializer`, `JavaScriptSerializer` (TypeNameHandling), `Json.NET` with `TypeNameHandling != None`, `DataContractSerializer`, `XmlSerializer` with arbitrary types.
- Ruby: `Marshal.load`, `YAML.load` (pre-Psych 4), `JSON.parse(create_additions:true)`, `Oj.load` (default mode), Rails cache store `:marshal`.
- Node.js: `node-serialize` unserialize(), funcster, serialize-javascript (with IIFE), eval-based JSON revivers.

## Magic bytes / fingerprints
Java `AC ED 00 05` (`rO0`); PHP `O:<n>:"Class":<n>:{...}` (also `a:`/`s:`/`i:`); Python pickle `80 04`/`80 05` (PROTO opcode); .NET BinaryFormatter `00 01 00 00 00 FF FF FF FF` (`AAEAAAD`); Ruby Marshal `04 08` (`BAgK`); ASP.NET ViewState base64 `/wEP`,`/wEX`,`/wET`; Phar `<?php __HALT_COMPILER();`; SnakeYAML tag prefix `!!javax.`/`!!org.`/`!!java.`.

## Java
`ObjectInputStream.readObject()` reconstructs ANY Serializable class on the classpath - NO type filter; the `(User)` cast happens AFTER the object graph is fully built and side effects fired. A class's private `readObject(ObjectInputStream in)` is the entry ramp.
### ysoserial chain selector
```
CommonsCollections1   # JDK <= 8u71 + commons-collections 3.x
CommonsCollections5/6 # any JDK + commons-collections 3.x
CommonsBeanutils1     # commons-beanutils + commons-collections
Groovy1               # groovy <= 2.4.3
Hibernate1            # hibernate 3.x
Jdk7u21               # pure JDK <= 7u21 (no external deps)
JRMPClient            # outbound JRMP (detection)
URLDNS "http://probe/"# blind probe DNS, no RCE (universal detection)
Spring1 / ROME / MozillaRhino1 / Click1 / Clojure / C3P0 (JNDI fetch)
```
Java 16+ needs `--add-opens` args to run ysoserial. Why patching individual gadgets fails: the backend sink survives; researchers find another reachable entry. Fix = don't deserialize untrusted data / JEP 290 ObjectInputFilter allowlist.
### SnakeYAML CVE-2022-1471: `Yaml.load()` instantiates arbitrary types via `!!javax...`/ScriptEngine -> RCE. Jackson polymorphic (`enableDefaultTyping`/`@JsonTypeInfo`) -> arbitrary type instantiation.

## PHP object injection
`O:4:"User":...` format. POP (Property-Oriented Programming) chains through `__destruct`/`__wakeup`/`__toString`/`__call`. Minimal (Sonar): a `LoggingClass` whose destructor writes `$this->content` to `$this->filename` -> serialize with `filename="shell.php"`, `content="<?php system($_GET[0]); ?>"` -> webshell dropped at request end. Primitives: destructor calling `$this->obj->method()`; `__toString` building a SQL query/file path; `__wakeup` calling eval/include/file_put_contents; `__call` forwarding to `call_user_func_array($this->callback,$this->args)`. Disclosed POP chains -> RCE: PrestaShop, Drupal CVE-2019-6340, Joomla, Magento, WordPress core, Pydio, phpBB, SuiteCRM. PHAR: file ops on `phar://` implicitly deserialize manifest metadata (pre-PHP 8 auto). Entry points: cookies, `__VIEWSTATE`-style session blobs, cache, API bodies.

## Python pickle
`pickle.loads()` runs a stack VM; the `REDUCE` opcode pops a callable+args tuple and calls them. `__reduce__` returning `(callable, args)` = a function call on load:
```python
class P:
    def __reduce__(self): return (os.system, ("id",))
pickle.dumps(P())  # -> bytes that call os.system("id") on load
```
No blocklist/sandbox/intercept. ML pipelines are the big surface: `torch.load`, `joblib`, `numpy allow_pickle`, HuggingFace model files. picklescan is a fragile blocklist (known bypasses). CVE-2025-32444 vLLM (CVSS 10). PyYAML `yaml.load` without SafeLoader instantiates Python objects.

## .NET
Dangerous formatters: BinaryFormatter, SoapFormatter, LosFormatter, ObjectStateFormatter, NetDataContractSerializer, Json.NET with TypeNameHandling. ysoserial.net ~15 gadget families incl. XAML. XAML `ObjectDataProvider` = universal .NET gadget (invokes arbitrary method, e.g. Process.Start). 
### ViewState: base64 `__VIEWSTATE` hidden field, deserialized by ObjectStateFormatter. Protected by `<machineKey>` HMAC + encryption. LEAK/brute of machineKey -> unauth RCE; ysoserial.net `TextFormattingRunProperties` is the canonical payload. SharePoint ToolShell CVE-2025-53770 (4,600+ attempts, 300+ orgs, July 2025). Fix: rotate machine keys, enable MAC validation, never disable ViewState MAC.

## Ruby
`Marshal.load` = decade of whack-a-mole. Gadget timeline: 2018 Luke Jahnke "Ruby 2.x Universal RCE" (elttam), CVE-2019-5420 (Rails 5.2 Marshal), 2019 YAML.load universal RCE, 2021/2022 William Bowling universal gadgets, 2024 Ruby 3.4 + Gem::SafeMarshal escape. Psych 4 (Ruby 3.1) made `safe_load` default. Marshal lurks in Rails cookies (secret_key_base), cache stores, Resque/Sidekiq jobs. `JSON.parse(create_additions:true)` and `Oj.load` default mode also unsafe.

## Node.js
`node-serialize` serializes functions as `_$$ND_FUNC$$_function(){...}` strings and `eval`s them on deserialize. Trailing `()` IIFE = immediate RCE (CVE-2017-5941):
```js
{rce:"_$$ND_FUNC$$_function(){require('child_process').exec('id')}()"}
serialize.unserialize(JSON.stringify(payload));
```
funcster, serialize-javascript similar. Prototype-pollution adjacency.

## Magic-method hooks (fired during/after deserialization)
| Language | Hooks |
|---|---|
| Java | readObject, readResolve, readObjectNoData, readExternal, validateObject, finalize |
| PHP | __wakeup, __unserialize, __destruct, __toString, __call, __invoke, __get, __set |
| Python pickle | __reduce__, __reduce_ex__, __setstate__, __getstate__, __new__ |
| .NET | [OnDeserializing], [OnDeserialized], ISerializable.GetObjectData, ctor(SerializationInfo), IDeserializationCallback.OnDeserialization |
| Ruby | marshal_load, _load, _dump_data, init_with (YAML), encode_with |

## Gadget-hunting methodology
1. Seed set: classes implementing the deserializable marker (Serializable / `__wakeup`/`__destruct` / `__reduce__` / [Serializable]).
2. Entry set: those whose deser-time methods do MORE than field assignment (call a method on a field, reflection, eval-equivalent).
3. Graph expansion: model "what methods does this call on fields I control?"; traverse backward from sinks (Runtime.exec/eval/system/include).
4. Constraint solving: each edge's type requirements (field assignable to an interface with the called method).
5. Serializability filter: every node must be deserializable by the target format.

## Automated gadget discovery / tools
Gadget Inspector (Java bytecode), JOOGIE, SerHyBrid, PHPGGC (PHP curated), Fickling (Python pickle decompiler/constructor), PickleBall (per-lib policy), ysoserial/ysoserial.net (~30 Java / ~15 .NET chains), marshalsec (Jackson/XStream/Kryo/Hessian/JYaml/Red5), GadgetProbe (DNS-based blind classpath fingerprinting), SerialKiller/not-so-serial (Java runtime allow/block), TrailOfBits Semgrep rules.

## Prevention (strongest first)
1. DON'T deserialize untrusted data - use JSON (no polymorphic typing)/Protobuf/MessagePack/CBOR, parse into FIXED known types (never "generic object").
2. If native format needed: HMAC-sign the blob with a server key, VERIFY before deserializing (only proves provenance; key leak = ASP.NET machineKey / Rails secret_key_base = trivial RCE).
3. Type allowlist at the deserializer: Java `ObjectInputFilter`/JEP 290; .NET abandon BinaryFormatter (SerializationBinder "cannot be made secure" per MS); Python subclass Unpickler override `find_class`; Ruby wrap Marshal (no built-in filter); PHP `unserialize($d,['allowed_classes'=>['X']])` (restricts instantiation but __wakeup/__destruct on allowed classes can still be abused).
4. Isolate the deserializer (separate process/container/sandbox, no network egress).
