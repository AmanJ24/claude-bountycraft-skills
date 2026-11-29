# PayloadsAllTheThings - Insecure Deserialization
Source: https://swisskyrepo.github.io/PayloadsAllTheThings/Insecure%20Deserialization/
Scraped: 2026-11-29

## Serialized format identifiers (magic bytes)
| Type | Header (Hex) | Header (Base64) | Indicators |
|---|---|---|---|
| .NET ViewState | `FF 01` | `/w` | hidden inputs around HTML forms (__VIEWSTATE) |
| .NET BinaryFormatter | `00 01 00 00 00 FF FF FF FF 01` | `AAEAAAD` | base64-decode, look for long `FF FF FF FF` |
| Java Serialized | `AC ED` | `rO` (rO0AB) | base64-decode first bytes |
| PHP Serialized | `4F 3A` (= `O:`) | `Tz` | prefixes `O:` (object), `a:` (array), `s:` (string), `i:`, `b:`; length indicators |
| Python Pickle | `80 04 95` | `gASV` | text opcodes `(lp0`, `S'Test'` |
| Ruby Marshal | `04 08` | `BAgK` | base64-decode, `\x04\x08` at start |

## POP gadgets (Property-Oriented Programming)
A POP gadget = a piece of code in an app class callable during deserialization. Characteristics: can be serialized; has public/accessible properties; implements a vulnerable magic method; has access to other callable classes. Chain them -> code execution.

## Per-language tool pointers
- Java: ysoserial, marshalsec
- PHP (object injection): phpggc
- Ruby: universal RCE gadget
- Python: pickle, PyYAML
- .NET: ysoserial.net

## Labs (PortSwigger) + DeserLab
PortSwigger: modify-objects, modify-data-types, use-app-functionality, arbitrary-object-injection-PHP, Java-Apache-Commons (pre-built), PHP-pre-built, Ruby-documented, custom-Java-chain, custom-PHP-chain, PHAR. Also NickstaDB/DeserLab (Java practice).

## Key reference cited
Instagram's Million Dollar Bug - Wesley Wineberg (2015): Ruby/Rails Marshal cookie RCE after leaking secret_key_base.
