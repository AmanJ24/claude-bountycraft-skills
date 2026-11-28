# HackerOne #294462 - Ruby: Net::FTP command injection in filenames (CVE-2017-17405) (staaldraad/Etienne Stalmans, 2017)
Source: https://hackerone.com/reports/294462
Scraped: 2026-11-29 | Disclosed 2017-12-19 | Weakness: Command Injection - Generic | Severity Low (0.1-3.9) | Resolved | Internet Bug Bounty

## Target type
Ruby standard library Net::FTP (a CLIENT library). Methods get/getbinaryfile/gettextfile/put/putbinaryfile/puttextfile.

## Root cause (Ruby/Perl Kernel#open pipe magic)
These methods use `Kernel#open(localfile, "w")` to open the local file. Ruby's `Kernel#open` (and Perl's 2-arg open) treats a filename starting with `|` as a COMMAND to execute (`open("|cmd","w")` runs `cmd`). The default `localfile = File.basename(remotefile)` - and `remotefile` is a string returned BY THE FTP SERVER (from LIST/NLST), with no guarantee it's a valid filename. So a malicious FTP server (or MITM) that returns a filename like `|echo hello` causes arbitrary command execution in the CLIENT when it downloads "all files".

## Exploitation
Malicious FTP server returns a filename `|echo hello`; client calls `ftp.gettextfile("|echo hello")` with default localfile -> `open("|echo hello","w")` -> runs `echo hello`. PoC server+client create a file `pang` containing `id` output.

## Impact
RCE in the FTP client via attacker-controlled filenames. (Rated Low because it needs the client to trust server-supplied filenames, but it's a real library-level RCE.)

## Fix
Replace `Kernel#open` with `File.open` (which does NOT interpret the `|` pipe prefix) - preserves behavior, removes the pipe magic. Ruby also audited CSV::open, File.read/binread/write/binwrite for the same `Kernel#open` risk.

## Lesson / pattern
Ruby `Kernel#open` / `IO.read`/`IO.write` and Perl's 2-arg `open` execute a command when the path begins with `|` (and read a command's output with trailing `|`). Any path from an untrusted source (FTP/HTTP filename, user upload name, DB value) flowing into these = command injection WITHOUT any shell call in the app's own code. Fix = `File.open` / 3-arg Perl open / explicit mode. A library's default argument (here `File.basename(remotefile)`) can silently carry attacker data into the sink.
