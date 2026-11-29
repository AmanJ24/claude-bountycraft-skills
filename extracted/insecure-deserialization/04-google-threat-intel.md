# Extracted: Google/Mandiant Hunting Deserialization Exploits
Source: 04-google-threat-intel-hunting.md | https://cloud.google.com/blog/topics/threat-intelligence/hunting-deserialization-exploits

- Vuln type / sub-variant: detection/hunting methodology + the 3 conditions + real CVEs.
- Target type: HTTP apps (session/cookie/form/ViewState/SOAP); also DCOM/JMS/JNDI.
- Recon signal (3 conditions for a deser vuln): (1) serialized object user-provided/modifiable; (2) app deserializes without validation; (3) deserialized by a part of the app with valuable gadget libs on the class path.
- Root cause: too much trust in user-tamperable data.
- Exploitation steps: replace a benign object (session token/ViewState) with one referencing gadget functions; ysoserial/ysoserial.net one-command payload. CVE-2019-18211 C1 CMS SOAP deser -> RCE (server returned 200 OK).
- Bypasses: ViewState encryption bypassed with viewgen + leaked/brute machineKey; ysoserial.net emits UTF-16LE (`0xFFFE`); base64 (can layer GZIP+base64).
- Impact: RCE, file upload, resource access; threat-actor-exploited (APT41 used .NET ViewState + Java deser).
- Bounty: n/a (defensive). Real CVEs: Exchange CVE-2021-42321, ManageEngine CVE-2020-10189, Jira CVE-2020-36239, Telerik CVE-2019-18935, Jenkins CVE-2016-9299, FoxGlove 2015 Commons-Collections wave (WebLogic/WebSphere/JBoss/Jenkins/OpenNMS).
- Lesson: hunt the CHAIN (gadget class-name strings in the payload) OR the PAYLOAD (DOS-header "This program cannot be run in DOS mode", commands). Detection surfaces: network (Snort on header+gadget strings), endpoint-dynamic (web server spawning cmd.exe/whoami), endpoint-static (YARA on decrypted logs). URLDNS = `HashMap+URL`. Deser is not HTTP-only (DCOM/JMS/JNDI; Log4Shell CVE-2021-44228 is JNDI injection whose stage-2 loads serialized Java classes).
