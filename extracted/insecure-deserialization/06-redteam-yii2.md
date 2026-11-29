# Extracted: RedTeam Pentesting - Trace Down a Gadget Chain (Yii2)
Source: 06-redteam-pentesting-yii2-gadget-chain.md | https://blog.redteam-pentesting.de/2021/deserialization-gadget-chain/

- Vuln type / sub-variant: custom PHP POP gadget-chain DISCOVERY (worked example), Yii2 framework, CVE-2020-15148.
- Target type: PHP app using Yii that unserializes a POST param (`UserForm[selected]`).
- Recon signal: a serialized PHP object in a request param; app uses a known framework (fingerprint Yii) -> hunt its source for a chain.
- Root cause: `unserialize()` on user data + a reachable POP chain in the framework.
- Exploitation steps (the methodology): grep `__destruct`/`__wakeup` (always fire) -> `BatchQueryResult.__destruct` -> `reset()` -> `$this->_dataReader->close()` (attacker picks `_dataReader` class) -> `DbSession.close()` -> `composeFields()` -> `call_user_func($this->writeCallback, $this)` (attacker-controlled callback) -> set `writeCallback=[ExpressionDependency,"evaluateDependency"]` (public wrapper for protected `generateDependencyData` which does `eval("return {$this->expression};")`). Build payload = minimal re-impl of classes (PHP serialization needs only class+property NAMES), `serialize(new BatchQueryResult($code))`, URL-encode (null bytes in private-prop names). `./phpggc -u Yii2/RCE2 'exit(passthru("whoami"));'`.
- Bypasses: call_user_func can't call protected methods -> find a public parent wrapper; default `$reusable=false` makes generateDependencyData fire.
- Impact: RCE (whoami -> www-data).
- Bounty: n/a (engagement; submitted chain to PHPGGC).
- Lesson: the generalizable chain-tracing method - kick-off magic method -> trace each call on attacker-controlled fields -> reach a sink (call_user_func/eval/include/file_put_contents/SQL). The patch (add `__wakeup` that throws) kills ONE chain; others may exist -> real fix is never deserializing untrusted data. PHP serialization depends only on namespace+class+property names, so a stub re-implementation suffices to craft the payload.
