# Object tampering, type juggling, and magic methods (Tier 1 & 2)

Distilled from notes 01, 03, 06. Paraphrased. The low-effort logic-abuse wins and the magic methods that enable object-injection exploits.

## Tier 1a: modify attributes (logic abuse, no gadget)
Decode the serialized object, edit an interesting attribute, re-encode - as long as it stays a VALID serialized object, the server rebuilds an object with your value (authenticity is never checked).
- Session cookie `O:4:"User":2:{s:8:"username";s:6:"carlos";s:7:"isAdmin";b:0;}` -> change `b:0` to `b:1` -> privilege escalation if the app does `if ($user->isAdmin === true)`.
- CRITICAL: update type labels AND length indicators when you change a value's length (`s:6:"carlos"` -> `s:5:"admin"`), or the object corrupts and won't deserialize. (Hackvertor auto-adjusts offsets for binary Java formats.)

## Tier 1b: modify data types (PHP loose comparison)
Deserialization PRESERVES the data type (a raw request param would always be a string). PHP `==`:
- `5 == "5"` -> true; `5 == "5 of something"` -> treated as `5 == 5` (leading number, rest ignored; still true on PHP 8).
- PHP 7.x: `0 == "Example string"` -> true (whole string -> int 0). So `$login['password'] == 0` with a stored password NOT starting with a digit -> auth bypass (set the password attribute to integer `0`). PHP 8: `0 == "str"` -> false (fixed).
Exploit: change `s:6:"secret"` to `i:0` in the password field -> the comparison passes.

## Tier 1c: use application functionality
The app may do a dangerous operation on a deserialized attribute. E.g. "Delete user" deletes `$user->image_location`; inject an object with `image_location` set to an arbitrary path (`/home/carlos/morale.txt`) -> deleting your account deletes that file. Any attribute that becomes a file path, SQL fragment, URL, or command argument is a lever.

## Tier 2: inject an arbitrary object
Deserialization does NOT check the class. Supply a serialized object of ANY class available to the app. The object is instantiated (and its deserialization magic method fires) even if a later type-cast throws. Find a class whose magic method does something dangerous with controllable attributes -> that's a one-step exploit, or the kick-off for a chain.

## Magic methods invoked during/after deserialization (the kick-off)
| Language | Hooks that fire |
|---|---|
| PHP | `__wakeup()` (on unserialize), `__unserialize()`, `__destruct()` (object destruction), `__toString()`, `__call()`, `__invoke()`, `__get`/`__set` |
| Java | custom `private void readObject(ObjectInputStream)`, `readResolve`, `readObjectNoData`, `readExternal`, `validateObject`, `finalize` |
| Python (pickle) | `__reduce__`/`__reduce_ex__` (returns `(callable,args)` -> called), `__setstate__`, `__getstate__`, `__new__` |
| .NET | `[OnDeserializing]`/`[OnDeserialized]`, `ISerializable.GetObjectData`, ctor(`SerializationInfo`), `IDeserializationCallback.OnDeserialization` |
| Ruby | `marshal_load`, `_load`, `_dump_data`, `init_with` (YAML), `encode_with` |
Magic methods aren't a vuln alone; they're dangerous when they handle attacker-controlled (deserialized) data. PHP `__destruct`/`__wakeup` ALWAYS fire -> grep these first when hunting a PHP chain (note 06).

## Crafting the object
For string formats (PHP, Ruby, .NET SOAP), edit the bytes directly or write a short script that builds and serializes the object (PHP serialization depends only on namespace+class+property NAMES, so a minimal stub re-implementation suffices - note 06). For binary (Java), write code in the target language to serialize; use Hackvertor for small byte edits.
