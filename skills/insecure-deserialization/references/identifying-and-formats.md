# Identifying serialized data, sinks, and detection

Distilled from notes 01, 02, 03, 04. Paraphrased. How to spot a serialized blob, where the sink is, and how to confirm deserialization blind.

## Magic-byte fingerprints (base64-decode the value first)
| Format | Hex header | Base64 prefix | Notes |
|---|---|---|---|
| Java serialized | `AC ED 00 05` | `rO0AB` / `rO` | ObjectOutputStream header |
| PHP serialized | `O:<n>:"Class":<n>:{...}` | `Tz` (`O:`=`4F 3A`) | also `a:` array, `s:` string, `i:` int, `b:` bool |
| Python pickle | `80 04` / `80 05` (proto 4/5) | `gASV` | PROTO opcode; text opcodes `(lp0`, `S'x'` |
| .NET BinaryFormatter | `00 01 00 00 00 FF FF FF FF` | `AAEAAAD` | SerializationHeaderRecord; long `FF FF FF FF` |
| .NET ViewState | - | `/wEP`, `/wEX`, `/wET` | hidden `__VIEWSTATE` field |
| Ruby Marshal | `04 08` | `BAgK` | major 4, minor 8 |
| Node node-serialize | - | - | `_$$ND_FUNC$$_function(){...}()` markers |
| SnakeYAML | - | - | tag prefixes `!!javax.`, `!!org.`, `!!java.` |
| Phar | `<?php __HALT_COMPILER();` | - | PHP-parsed manifest metadata |
ysoserial.net emits UTF-16LE for most .NET formatters (payloads start `0xFFFE`). Encoding is usually base64, sometimes GZIP+base64 layered.

## Sink functions to grep (whitebox) / infer (blackbox)
- **Java:** `ObjectInputStream.readObject()`, `XMLDecoder.readObject()`, `XStream.fromXML()`, SnakeYAML `Yaml.load()`, Jackson `ObjectMapper` with `enableDefaultTyping()`/`@JsonTypeInfo`, `Kryo.readObject()`, Hessian/Castor/Burlap.
- **PHP:** `unserialize()`, `phar://` wrapper (ANY filesystem op triggers), `yaml_parse()`, Laminas/Zend_Serializer, Symfony Serializer XML.
- **Python:** `pickle.loads/load`, `cPickle`, `joblib.load`, `torch.load`, `numpy.load(allow_pickle=True)`, `yaml.load` (unsafe), `shelve`, `dill.loads`, `marshal.loads`, `jsonpickle.decode`.
- **.NET:** `BinaryFormatter.Deserialize`, `SoapFormatter`, `LosFormatter`, `ObjectStateFormatter`, `NetDataContractSerializer`, `JavaScriptSerializer`/`Json.NET` with `TypeNameHandling != None`, `DataContractSerializer`/`XmlSerializer` with arbitrary types.
- **Ruby:** `Marshal.load`, `YAML.load` (pre-Psych 4), `JSON.parse(create_additions:true)`, `Oj.load` (default mode), Rails cache store `:marshal`.
- **Node.js:** `node-serialize` `unserialize()`, `funcster`, `serialize-javascript` (with IIFE), eval-based JSON revivers.

## The three conditions for a deserialization vuln (note 04)
1. The serialized object is user-provided or user-modifiable.
2. The app deserializes and uses it WITHOUT validation.
3. It is deserialized by a part of the app with valuable gadget libraries on the class path.

## Where blobs cross trust boundaries
Session/auth cookies (PHP `unserialize($_COOKIE)`, Rails Marshal cookie, ASP.NET `__VIEWSTATE`), hidden form fields, API/SOAP bodies, content-negotiated XML/binary, cache entries (Rails `:marshal`, pickle-in-Redis), message-queue jobs (Resque/Sidekiq), ML model files (`torch.load`), uploaded files (PHAR). Not HTTP-only: DCOM, JMS, JNDI (Log4Shell stage-2 loads serialized Java classes).

## Blind detection (no visible output)
- **URLDNS (Java):** `ysoserial URLDNS "http://<collab>"` - triggers a DNS lookup; library-independent, works on any Java version -> the most universal DETECTION. A Collaborator hit = deserialization occurred (NOT proof RCE is reachable).
- **JRMPClient (Java):** server opens a TCP connection to a supplied raw IP; use when DNS is firewalled - a local IP responds fast, a firewalled external IP hangs/delays = blind detection via timing.
- **GadgetProbe (Java):** DNS-based blind fingerprinting of which classes are on the classpath (pick a working chain).
- **Hunt strings (defensive, note 04):** gadget class names in the payload, or payload markers (`This program cannot be run in DOS mode`, embedded commands); Mandiant HeySerial generates Snort/YARA from chains/keywords/object-types.
