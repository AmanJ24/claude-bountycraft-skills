# Gadget chains: pre-built, documented, and custom (Tier 3)

Distilled from notes 01, 03, 04, 06. Paraphrased. Turning deserialization into RCE via chains of existing code.

## What a gadget chain is
A gadget = a code snippet in the app or its libraries. The attacker controls only the DATA; all code already exists. A magic method invoked during deserialization (kick-off) passes controllable data through a series of method calls into a dangerous SINK (`Runtime.exec`, `eval`, `system`, `include`, `call_user_func`). Most real deserialization vulns are only exploitable via a chain. The vuln is deserializing untrusted data - NOT the gadget's presence (plugging one chain leaves others + memory-corruption vectors).

## Pre-built chains (blackbox, try first)
Shared libraries mean a chain that works on one site works on any site using that library.
- **ysoserial (Java):** `java -jar ysoserial.jar <Chain> "<cmd>"`. Java 16+ needs `--add-opens=java.xml/...=ALL-UNNAMED` (several). Chain selector:
  - `CommonsCollections1` (JDK <=8u71 + commons-collections 3.x), `CommonsCollections5`/`6` (any JDK + CC 3.x), `CommonsBeanutils1`, `Groovy1` (<=2.4.3), `Hibernate1`, `Jdk7u21` (pure JDK <=7u21), `Spring1`, `ROME`, `MozillaRhino1`, `Click1`, `Clojure`, `C3P0` (JNDI fetch).
  - Detection-only: `URLDNS` (DNS, any version), `JRMPClient` (TCP). Trial and error on the library/JDK.
- **phpggc (PHP):** `phpggc <Framework/Chain> <cmd>` (e.g. `Yii2/RCE2`, `Monolog/RCE*`, `Laravel/RCE*`, `Symfony/*`, `WordPress/*`, `Drupal7/*`). `-u` url-encodes, `-f`/`-p` for phar.
- **ysoserial.net (.NET):** ~15 gadget families; XAML `ObjectDataProvider` is the universal gadget (invokes an arbitrary method, e.g. `Process.Start`); `TextFormattingRunProperties` is the ViewState payload. ViewPlugin/formatter must match.
- **marshalsec (Java):** non-JDK formats (Jackson, XStream, Kryo, Hessian, JYaml, Red5, JSON-IO) when the sink is one of those.
- **Ruby:** documented universal Marshal/YAML gadgets (Jahnke 2018, Bowling 2021/2022) - adapt the public PoC by hand.

## Documented chains (adapt by hand)
If no tool targets the framework, search for a documented exploit and adapt it (sometimes serialize the object yourself). PortSwigger's Ruby lab uses a documented chain pasted as a crafted blob.

## Custom chains - source-driven hunting (the general method, note 06)
Needs source (or a known open-source framework). Steps:
1. **Kick-off:** grep for a magic method invoked during deserialization (`__destruct`/`__wakeup` in PHP; a class's own `readObject` in Java; `__reduce__` in Python). Check if it directly does anything dangerous with controllable attributes.
2. **Follow the calls:** it calls `$this->obj->method()` where `obj` is an attacker-chosen class. Find a class with a useful `method()`; track which values you control at each hop.
3. **Reach a sink:** repeat until you reach `call_user_func`/`eval`/`include`/`file_put_contents`/`Runtime.exec`/SQL - or a dead end.
4. **Visibility gotchas:** `call_user_func` can't call `protected`/`private` methods -> find a PUBLIC wrapper (often in a parent class). Default property values can gate a branch (Yii2 `$reusable=false` makes the eval path fire).
5. **Build the payload:** write a minimal re-implementation (PHP needs only matching class+property NAMES) and `serialize()` it; URL-encode if there are null bytes (private-property names serialize as `\0Class\0prop`).

### Worked example (Yii2, CVE-2020-15148)
`BatchQueryResult.__destruct` -> `reset()` -> `$this->_dataReader->close()` -> `DbSession.close()` -> `composeFields()` -> `call_user_func($this->writeCallback, $this)` with `writeCallback=[ExpressionDependency,"evaluateDependency"]` -> `generateDependencyData()` -> `eval("return {$this->expression};")`. Payload: `O:23:"yii\db\BatchQueryResult":1:{...DbSession...writeCallback...ExpressionDependency...expression=exit(passthru("whoami"));...evaluateDependency...}`. Needs an active PHP session. (`./phpggc -u Yii2/RCE2 'exit(passthru("whoami"));'`.) Patch = `__wakeup` that throws (kills ONE chain only).

## Memory-corruption fallback
If gadget chains fail, publicly documented memory-corruption vulns in `unserialize()`/parsers can give RCE - unserialize() is rarely hardened and exposes huge attack surface.
