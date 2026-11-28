# Het Patel: NoSQLi exploitation techniques (practitioner writeup)

- **Vuln type / sub-variant:** syntax injection + operator injection; $where JS extraction + field enumeration.
- **Target type:** MongoDB product lookup (URL), login (JSON), user lookup.
- **Recon signal:** fuzz `'"`{ ;$Foo}`; single `'` breaks, boolean differential `'+&&+0+&&+'x` vs `+1+`.
- **Root cause:** raw input parsed in MongoDB queries without sanitization.
- **Exploitation steps:**
  1. Syntax override `shoes'||'1'=='1`; null-byte `fizzy'%00` drops `this.released==1`.
  2. Operator auth bypass `{"username":{"$ne":"invalid"},"password":{"$ne":"invalid"}}`; target `{"$in":["admin"]}`.
  3. $where exfil `admin' && this.password[0]=='a' || 'a'=='b`; field-identify `this.username!=''` vs `this.foo!=''`.
  4. Inject `$where`: `"$where":"1"` vs `"0"`; field names `Object.keys(this)[0].match('^.{0}a.*')`.
- **Bypasses used:** null-byte, tautology.
- **Impact:** login bypass, data dump, hidden/unreleased records, privilege escalation.
- **Bounty:** not stated (educational writeup).
- **Lesson / pattern:** a real bug-hunter writeup that follows the PortSwigger methodology verbatim - confirms it is the de-facto NoSQLi bug-bounty workflow in the wild.
- **Source:**
  - Title: NoSQL Injection: Exploitation Techniques and Attack Scenarios
  - Author: Het Patel (InfoSec Write-ups)
  - URL: https://infosecwriteups.com/nosql-injection-exploitation-techniques-and-attack-scenarios-434ebec61dbd
  - Date: 2025-07-25
  - Disclosed report: none
  - Raw file: `sources/nosqli/15-hetpatel-infosecwriteups.md`
