# Google Cloud / Mandiant - Now You Serial, Now You Don't: Hunting Deserialization Exploits (Alyssa Rahman, 2021)
Source: https://cloud.google.com/blog/topics/threat-intelligence/hunting-deserialization-exploits
Scraped: 2026-11-29

## Three conditions for a deserialization vuln
1. The serialized object is provided by / modifiable by a user.
2. The app deserializes and uses it WITHOUT validation.
3. The object is deserialized by a part of the app with valuable libraries on the "class path" (gadgets).
Exploit = replace a benign object (session token, ViewState) with one referencing gadget functions/types; chain gadgets because dangerous functions aren't directly accessible. ysoserial/ysoserial.net consolidate public chains -> one-command payload generation.

## Where serialized blobs appear
Session/state data, Cookies, HTML form inputs (.NET ViewState), SOAP bodies, API params. CVE-2019-18211 (C1 CMS): SOAP request deserialized -> RCE, server returned 200 OK.

## Object types / headers (fingerprints)
- Java Serialized: `AC ED` / `rO`
- .NET ViewState: `FF 01` / `/w`
- Python Pickle: `80 04 95` / `gASV`
- PHP Serialized: `4F 3A` (`O:`) / `Tz` (regex `O:[0-9]+:` to avoid FPs)
.NET formatters: BinaryFormatter, LosFormatter, NetDataContractSerializer, Json.NET, SoapFormatter. ysoserial.net emits UTF-16LE for most formatters (payloads start `0xFFFE`). Encoding usually base64 (can layer GZIP+base64). ViewState often encrypted (static/default/brute-forceable machineKey -> viewgen tool encrypts with a known key).

## Varying protocols
Not just HTTP: .NET deser over Managed DCOM (Project Zero 2017), Java JMS/JNDI object injection (BlackHat 2016), Log4Shell CVE-2021-44228 (JNDI injection, stage-2 loads serialized Java classes via rogue-jndi).

## Detection surface
- Network (most direct): observe the exploit request (Snort rules on the serialized header + gadget class/keyword strings).
- Endpoint-Dynamic: anomalous process exec from web servers (IIS running `cmd.exe /c whoami`) - only catches successful RCE.
- Endpoint-Static: YARA on decrypted requests in server logs.
Hunt for the CHAIN (gadget class names in the payload) OR the PAYLOAD (DOS-header "This program cannot be run in DOS mode", malicious commands). Mandiant's HeySerial.py generates Snort/YARA rules from chains/keywords/object-types/encodings; CheckYoself.py validates. URLDNS chain = `java.util.HashMap+java.net.URL`. Snort flowbits to correlate request+response and suppress noise (ignore 301/404; a Java-chain request with an IIS response is unlikely real).

## Real CVEs cited (threat-actor-exploited, incl. APT41)
Exchange CVE-2021-42321, Zoho ManageEngine CVE-2020-10189, Jira CVE-2020-36239, Telerik UI CVE-2019-18935, Jenkins CVE-2016-9299, C1 CMS CVE-2019-18211; FoxGlove 2015 "WebLogic/WebSphere/JBoss/Jenkins/OpenNMS" Apache Commons Collections wave. APT41 used .NET ViewState + Java deser against North American companies/governments.

## Key talks referenced
Frohoff/Lawrence "Marshalling Pickles" (2015, the origin), marshalsec (Bechler 2017), "Friday the 13th JSON Attacks" (Munoz/Mirosh 2017), Forshaw ".NET serialization" (2012), Soroush Dalili ViewState (2019).
