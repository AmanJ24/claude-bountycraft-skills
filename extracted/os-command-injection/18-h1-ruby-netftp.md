# Extracted: H1 #294462 Ruby Net::FTP Kernel#open pipe RCE (CVE-2017-17405)
Source: 18-h1-ruby-netftp-filename-command-injection.md | https://hackerone.com/reports/294462

- Vuln type / sub-variant: library-level command injection via Ruby `Kernel#open` pipe-filename magic (no shell call in app code).
- Target type: Ruby Net::FTP client (get/gettextfile/putbinaryfile etc.).
- Recon signal: a path from an untrusted source (FTP/HTTP filename, upload name, DB value) flowing into Ruby `Kernel#open`/`IO.read`/`IO.write` (or Perl 2-arg open).
- Root cause: `Kernel#open("|cmd","w")` executes `cmd` (leading `|` = run command). Default `localfile = File.basename(remotefile)` where remotefile is server-supplied (LIST/NLST) -> attacker controls the path.
- Exploitation steps: malicious FTP server returns filename `|echo hello`; client `gettextfile` with default localfile -> `open("|echo hello","w")` runs it.
- Bypasses: n/a (magic behavior).
- Impact: RCE in the client. Low severity (needs trusting server filenames) but real. CVE-2017-17405.
- Bounty: (hidden, Internet Bug Bounty).
- Lesson: Ruby `Kernel#open`/`IO.read`/`IO.write` and Perl 2-arg `open` run a command when the path begins (or ends) with `|`. Untrusted path -> these = command injection with NO shell in the app's own code. Fix = `File.open` / 3-arg Perl open. A library default argument can silently carry attacker data into the sink.
