# Extracted: HackTricks Command Injection
Source: 04-hacktricks-command-injection.md | https://hacktricks.wiki/en/pentesting-web/command-injection.html

- Vuln type / sub-variant: modern real-world patterns - Node exec, argv/option injection, ExifTool newline, JVM args, executable-selection, second-order, log-poisoning, cert-PEM, bash-arithmetic, runkit.
- Target type: Node child_process, CGI routers (/cgi-bin/x.cgi?topicurl=), image/PDF/metadata tools, Java launchers, PaperCut, Savane/GPG, NetScaler/Zimbra log processors, cert upload, network devices.
- Recon signal: input into exec()/proc_open string; a value starting with `-`/`--` accepted; a stored field later consumed by a privileged job; a log an unauth user can write then a scheduled reader parses.
- Root cause: shell string (exec/`/bin/sh -c`) OR argv parsing of `-`-prefixed values even with execve (no shell).
- Exploitation steps: `ls %0A id`; Node `exec(\`... ${x}\`)` -> fix execFile array; argv `curl -o /tmp/x`/`tcpdump -z /path/script.sh`/`ping -c 100000`; ExifTool `-if` via newline in JSON key (Gotenberg); JVM `-XX:OnOutOfMemoryError="<cmd>" -XX:MaxMetaspaceSize=16m`; PaperCut traversal `faxProviderModel=..\..\Windows\System32\cmd` + arg template `/c whoami`; Savane email `` a`touch${IFS}/tmp/x`@attacker `` consumed by Test-GPG; NetScaler log-poison -> later backtick find.
- Bypasses: argv injection needs NO shell metachars; bash arithmetic re-tokenization `h=gPath['sleep 5']`; numeric-prefix check `saml_id=1%26http://$(whoami)`.
- Impact: RCE (Synology Photos Pwn2Own 2024, PaperCut, TOTOLINK unauth).
- Bounty: n/a (reference; many CVEs).
- Lesson: option/argument injection is RCE without a shell - trace the SAVED FILENAME / stored field into the command builder, not just content; an immediate HTTP response is NOT proof for log-poisoning/second-order (execution happens later at the scheduled reader/sink).
