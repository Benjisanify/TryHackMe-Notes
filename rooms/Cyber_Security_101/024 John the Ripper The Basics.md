# TryHackMe: John the Ripper: The Basics
> Room URL: https://tryhackme.com/room/johntheripperbasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Password‑Cracking‑John‑The‑Ripper‑Hash‑Attacks

## Room Goal
Learn **John the Ripper**, the popular open‑source multi‑platform hash‑cracking utility. Practice dictionary‑attack cracking against raw hashes, Windows NTLM hashes, Linux `/etc/shadow` password hashes, password‑protected ZIP/RAR archives, and passphrase‑locked SSH private keys. Understand supporting helper utilities (`unshadow`, `zip2john`, `rar2john`, `ssh2john`), single‑crack mode and custom cracking rules. Lab uses downloadable task files; can run on AttackBox, VM or local Kali. Builds knowledge from the prior **Hashing Basics** room.

## Prerequisites
- Completed Cryptography trilogy: Cryptography Basics, Public Key Cryptography Basics, **Hashing Basics**
- Basic Linux command‑line skills
- Download task zip‑file from room; AttackBox includes pre‑installed John‑the‑Ripper + `rockyou.txt` wordlist

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: John the Ripper (“john”) is fast, flexible password‑cracking tool supporting many hash and encrypted‑file formats. Cracking logic: generate guess passwords, compute corresponding hash and compare against target stolen hash value.
- Learning Objectives:
  - Crack generic raw hashes using wordlists
  - Crack Windows NTLM authentication hashes
  - Process & crack Linux `/etc/shadow` password‑hashes with `unshadow`
  - Use single‑crack mode leveraging username context for guesses
  - Write custom cracking rules to mutate dictionary words
  - Crack password‑protected ZIP and RAR archives
  - Crack passphrase‑protected SSH private‑key (`id_rsa`) files
- Download room task‑files zip archive; mark task finished.

### Task 2 — Basic Terms
Important password‑cracking vocabulary:
1. **Hash**: One‑way cryptographic digest of a password
2. **Wordlist**: Text file containing candidate passwords (e.g. `rockyou.txt` — very common real‑world wordlist)
3. **Dictionary attack**: Test every entry inside wordlist against target hash
4. **Hash format**: Algorithm identifier john needs to correctly process hash (`raw‑md5`, `ntlm`, `sha512crypt`, `bcrypt`)
5. **Helper converters**: Tools that convert non‑standard encrypted‑files into john‑readable hash format (`unshadow`, `zip2john`, `rar2john`, `ssh2john`)

> Note: Auto‑detection of hash format by john can sometimes fail; manually specify `--format=` for reliability.
- Read definitions; mark task done.

### Task 3 — Setting Up Your System
Deployment options:
1. TryHackMe AttackBox (pre‑installed john suite + rockyou wordlist at `/usr/share/wordlists/rockyou.txt`)
2. Kali Linux
3. Local install John‑the‑Ripper community edition.

> Verify wordlist exists; if needed decompress rockyou: `gunzip /usr/share/wordlists/rockyou.txt.gz`
- Prepare environment and extract downloaded task‑files; mark task complete.

### Task 4 — Cracking Basic Hashes
**Basic john syntax**:
```bash
john --wordlist=/path/to/wordlist.txt hashfile.txt
# Manually specify hash‑format (recommended over auto‑detect)
john --wordlist=/usr/share/wordlists/rockyou.txt --format=raw‑md5 hashfile.txt
```
- `--wordlist`: enables dictionary‑attack mode and provides path to wordlist
- `--format`: force specific hash‑algorithm format (avoids unreliable auto‑detection)
- Hash‑file contains one hash per line.
- Once cracked, john stores results in its pot file; re‑run same command to show already‑found passwords without re‑cracking.

Lab workflow:
1. Navigate to Task04 directory with sample raw hash files.
2. Execute dictionary‑attack with rockyou wordlist, specify correct format flags.
3. Recover plain‑text passwords from hash samples.
- Answer investigative lab‑questions; mark task finished.

### Task 5 — Cracking Windows Authentication Hashes
Windows stores local user passwords as **NTLM hashes**.
- John format identifier for NTLM: `--format=ntlm`

Example command:
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=ntlm windows_hashes.txt
```
> These NTLM hashes are commonly extracted from dumped Windows SAM registry hive during penetration‑testing / IR investigations.
Lab workflow:
1. Load provided Windows NTLM hash sample file.
2. Run john with `ntlm` format flag and rockyou wordlist.
- Answer lab‑questions for cracked Windows passwords; mark task done.

### Task 6 — Cracking /etc/shadow Hashes
Linux stores password‑hashes inside `/etc/shadow`; user account metadata lives in `/etc/passwd`.
- `unshadow` (john suite helper tool): combines passwd + shadow files into single john‑compatible input file.

`unshadow` syntax:
```bash
unshadow passwd.txt shadow.txt > unshadowed_hashes.txt
```
- Output file combines username and shadow‑hash data.
- Common format for modern Linux: `sha512crypt` (`$6$` prefix inside shadow).

Full cracking workflow:
```bash
unshadow passwd.txt shadow.txt > unshadowed.txt
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

Lab workflow:
1. Use provided sample `passwd.txt` and `shadow.txt` task files.
2. Run `unshadow` utility to merge them.
3. Launch john dictionary‑attack against unshadowed output file, recover user passwords including root.
- Answer lab‑questions including root password; mark task complete.

### Task 7 — Single Crack Mode
`--single` single‑crack mode: uses **username information** to generate password guesses (mutates the username itself as candidate passwords). Great when passwords are based on account‑name.

Requirements: Hash‑file entries must be prefixed with corresponding username e.g. `joker:7bf6d9bb82bed1302f331fc6b816aada`

Command example:
```bash
john --single --format=raw‑md5 userprefixed_hash.txt
```
> Single‑mode does **not** use external wordlist; generates guesses from username metadata.

Lab workflow:
1. Work with Task07 pre‑formatted username‑prefixed hash file.
2. Run john in single‑crack mode and retrieve password.
- Answer single‑mode lab‑question; mark task finished.

### Task 8 — Custom Rules
Custom rules extend john’s guessing capabilities by mutating wordlist entries (add numbers, suffixes, capitalisation, symbols). Exploits **predictable human password‑complexity patterns**.

Rule syntax example:
- `Az"[A‑Z]"` append uppercase letter at end of word.
- Custom rules are defined inside john’s configuration file. Invoke rule with `--rule=RuleName`.
```bash
john --wordlist=rockyou.txt --rule=THMRules hashfile.txt
```

Lab workflow:
1. Study rule syntax examples from task description.
2. Answer rule‑related knowledge‑check questions.
> Question highlights: Custom rules exploit password complexity predictability; flag to invoke custom rule `--rule=THMRules`.
- Mark task done.

### Task 9 — Cracking Password‑Protected Zip Files
Use helper `zip2john`: converts password‑locked zip archive into john‑readable hash output.

Workflow:
```bash
# Convert zip archive to hash‑file
zip2john secure.zip > zip_hash.txt
# Crack the generated hash file
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
```
> John auto‑detects zip‑hash format so manual `--format` is usually unnecessary.

Lab workflow:
1. Use task provided `secure.zip` password‑protected archive.
2. Run `zip2john` conversion then john dictionary‑attack.
3. Recover zip password, extract archive and read flag file inside.
- Answer zip‑password and flag lab‑questions; mark task complete.

### Task 10 — Cracking Password‑Protected RAR Archives
Helper utility: `rar2john` for password‑protected RAR archives.

Workflow:
```bash
rar2john protected.rar > rar_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
```
Lab workflow:
1. Process sample password‑locked rar file from task‑files.
2. Convert with `rar2john` then crack hash with wordlist.
- Answer RAR archive lab‑questions; mark task finished.

### Task 11 — Cracking SSH Keys with John
Passphrase‑protected SSH private key (`id_rsa`) cannot be used without passphrase. Use `ssh2john` convert the private‑key file to john‑crackable hash format.

> Note: Depending on environment command may be `ssh2john` / `ssh2john.py` / `python3 /opt/john/ssh2john.py`

Workflow:
```bash
python3 /opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```
Lab workflow:
1. Use task‑provided passphrase‑locked `id_rsa` private‑key file.
2. Convert file with `ssh2john` script.
3. Run dictionary‑attack to recover SSH key passphrase.
- Answer SSH passphrase lab‑question; mark task done.

### Task 12 — Further Reading
- Additional references for advanced john usage, rule‑sets, performance tuning, GPU cracking.
- Reading‑only task; mark finished.

## What I Learned
- John‑the‑Ripper is versatile open‑source password‑cracking tool; dictionary‑attack uses wordlists such as `rockyou.txt`.
- Core syntax: `john --wordlist=<wordlist> --format=<hash‑format> hashfile.txt`. Manual `--format` is preferred over unreliable auto‑detection.
- Helper conversion utilities are critical for non‑hash inputs:
  - `unshadow`: merge `/etc/passwd` + `/etc/shadow` for Linux password cracking
  - `zip2john` / `rar2john`: convert password‑protected archives to john‑hash
  - `ssh2john`: convert passphrase‑locked SSH private‑key `id_rsa`
- `--single` single‑crack mode: generate guesses derived from usernames; hash‑file needs `username:hash` formatting, no external wordlist.
- Custom rules mutate word‑list words to mimic real‑world human‑password patterns; invoked with `--rule=<rulename>`.
- Common target formats: Windows NTLM (`ntlm`), Linux sha512crypt (`sha512crypt`), raw MD5 (`raw‑md5`).
- John stores already‑cracked passwords in its pot‑file; re‑running command prints existing results without re‑cracking.

## Challenges & Observations
> - Auto‑detect hash format sometimes fails; always manually specify `--format=` when you know the hash‑algorithm.
> - `unshadow` requires copies of **both** `/etc/passwd` and `/etc/shadow` from compromised Linux target.
> - Single‑crack mode (`--single`) only works correctly when hash‑file entries start with username.
> - Remember `ssh2john` is a conversion helper; john itself cannot directly read raw id_rsa private‑key files.

## Useful Notes
> John the Ripper Cheat‑Sheet
```bash
# Basic dictionary‑attack
john --wordlist=/usr/share/wordlists/rockyou.txt --format=raw‑md5 hashes.txt

# Windows NTLM
john --wordlist=/usr/share/wordlists/rockyou.txt --format=ntlm win_hash.txt

# Linux /etc/shadow workflow
unshadow passwd.txt shadow.txt > unshadowed.txt
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt

# Single‑crack mode (username:hash format)
john --single --format=raw‑md5 user_hash.txt

# Custom rule
john --wordlist=rockyou.txt --rule=THMRules hashfile.txt

# Zip cracking
zip2john secure.zip > zip_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt

# Rar cracking
rar2john protected.rar > rar_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt

# SSH id_rsa passphrase cracking
python3 /opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```
> Important wordlist path (AttackBox/Kali): `/usr/share/wordlists/rockyou.txt`

## Personal Takeaways
> Password cracking is common activity in penetration‑testing and incident‑response when you extract password‑hashes from compromised systems. John‑the‑Ripper supports many formats beyond simple raw hashes, including archives and SSH private‑keys. Understanding helper conversion tools is half the battle; raw encrypted files cannot be fed directly to john. Dictionary quality and custom rules heavily impact cracking success rates.
