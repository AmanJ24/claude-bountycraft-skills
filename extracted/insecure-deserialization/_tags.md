# Insecure deserialization extracted notes - tag index

## By language
- Java (readObject, ysoserial, Commons Collections, JEP290): 01, 03, 04
- PHP (unserialize, POP, __destruct/__wakeup, phpggc, PHAR): 01, 02, 03, 06
- Python (pickle __reduce__, torch.load, ML): 02, 03
- .NET (BinaryFormatter, ViewState/machineKey, ysoserial.net, XAML ObjectDataProvider): 02, 03, 04
- Ruby (Marshal.load, YAML, Rails cookie, secret_token): 03, 13
- Node.js (node-serialize IIFE eval): 03

## By sub-variant / technique
- format identification (magic bytes): 02, 03, 04
- attribute tampering / privesc: 01
- PHP type juggling (loose ==): 01
- use application functionality (arbitrary file op): 01
- arbitrary object injection: 01
- pre-built gadget chains (ysoserial/phpggc/ysoserial.net): 01, 03, 04
- custom POP chain hunting (worked): 01, 06
- PHAR deserialization: 01, 03
- ViewState / leaked machineKey: 03, 04
- leaked signing key -> signed-cookie RCE: 13, 03
- Python pickle __reduce__: 03
- memory corruption via unserialize(): 01
- DoS (billion-laughs): 03

## By detection
- URLDNS (universal Java DNS detection): 01, 03, 04
- JRMPClient (firewalled-DNS TCP detection): 01
- GadgetProbe (DNS classpath fingerprint): 03
- magic-byte / gadget-string hunting (HeySerial, Snort/YARA): 04, 03

## Magic-method hooks (kick-off): 01, 03, 06 (PHP __destruct/__wakeup), 03 (full table all langs)

## Gadget-hunting methodology: 06 (worked PHP), 03 (generalized 5-step)

## Tools: ysoserial/ysoserial.net/marshalsec/phpggc/Fickling/GadgetProbe/Gadget-Inspector - 03, 04, 02

## Prevention: 03 (hierarchy), 01 (don't deserialize untrusted), 13 (protect signing keys)

## CVE index
- CVE-2013-3221 Rails cookie Marshal: 13
- CVE-2015-7501 Commons Collections wave / FoxGlove: 04
- CVE-2017-5941 node-serialize: 03
- CVE-2019-6340 Drupal POP: 03
- CVE-2019-18935 Telerik, CVE-2020-10189 ManageEngine, CVE-2020-36239 Jira, CVE-2021-42321 Exchange, CVE-2016-9299 Jenkins: 04
- CVE-2020-15148 Yii2 PHP POP: 06
- CVE-2022-1471 SnakeYAML, CVE-2025-32444 vLLM pickle, CVE-2025-53770 SharePoint ViewState ToolShell: 03

## Real-world disclosed
- 06 RedTeam Yii2 worked chain (CVE-2020-15148)
- 13 Instagram Million Dollar Bug (Ruby/Rails Marshal cookie, Wineberg)
- (via 04) C1 CMS SOAP, APT41 ViewState/Java campaigns
