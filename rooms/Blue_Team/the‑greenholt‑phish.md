# TryHackMe: The Greenholt Phish
> Room URL: https://tryhackme.com/room/phishingemails5fgjlzxc
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Phishing‑Analysis / Practical‑Challenge / SAL1 Prep

## Room Goal
Capstone practical challenge for the Phishing Analysis module. You act as a SOC analyst investigating a user‑forwarded suspicious email reported by a Greenholt‑PLC sales employee. Work with the provided `challenge.eml` sample in a lab VM, inspect headers, spot spoofing red‑flags, perform DNS lookups for SPF/DMARC, extract the attachment and analyse it with VirusTotal to uncover deception. Combine all prior phishing‑analysis knowledge to determine if the message is legitimate or malicious phishing. Premium challenge room, deployable VM included.

## Prerequisites
- Completed the four preceding phishing rooms: Phishing Analysis Fundamentals, Phishing Emails in Action, Phishing Analysis Tools, Phishing Prevention
- Skills: Inspect raw `.eml` source, interpret `Reply‑To` spoofing, X‑Originating‑IP, dig/whois DNS lookups, VirusTotal static file analysis, defang IOCs
- Deploy lab VM; `challenge.eml` located on desktop; open sample with Thunderbird mail client.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — A Message That Doesn’t Add Up
- Room scenario: A Greenholt PLC sales executive receives an unexpected email supposedly from customer “Mr. James Jackson”. The employee notes red‑flags: generic greeting “Good day”, he never expected this payment transfer, and there is an unsolicited attached file. He forwards the suspicious `.eml` to SOC for investigation. Your job is to analyse the artifact and confirm it is a phishing lure.

**Lab workflow steps:**
1. Start VM, navigate to desktop, locate `challenge.eml`.
2. Right‑click → `Open With Other Application` → select Thunderbird to load the email sample.
3. Observe rendered email content: subject includes transfer reference number, fake SWIFT payment notification, claims receipt is attached.
4. Inspect visible metadata: From display‑name, Reply‑To address (critical red‑flag: **Reply‑To differs completely from From‑address**).
5. Open raw message source (`Ctrl+U` / View‑>Message Source):
    - Extract X‑Originating‑IP value
    - Review Received SMTP hop chain
    - Extract Return‑Path domain
6. Use Linux terminal utilities:
    - `whois <ip>`: Look‑up the organisation owning the originating sending‑IP
    - `dig TXT <domain>`: Query SPF DNS‑TXT record for Return‑Path domain
    - `dig TXT _dmarc.<domain>`: Query DMARC DNS record
7. Extract the attachment from the eml file; note the misleading filename `SWT_#09674321____PDF__.CAB`. It pretends to be a PDF receipt.
8. Compute SHA256 hash of the attachment (`sha256sum` command). Submit hash to VirusTotal for static analysis.
9. VirusTotal reveals the real underlying file‑type: it is an **RAR archive**, masquerading as PDF/CAB file, classic file‑name obfuscation trick used in phishing.
10. Compile all findings: document red‑flags (Reply‑To mismatch, unexpected attachment, deceptive filename, sending‑IP not associated with the purported sender organisation). Conclude this is a malicious phishing email, not legitimate business mail.
- Answer all challenge questions derived from eml headers, DNS look‑ups and VirusTotal results; mark task finished.

### Task 2 — Conclusion (implicit challenge wrap‑up)
- Recap of key red‑flags uncovered in this real‑world‑style phishing sample:
    1. Mismatch between `From` display‑address and `Reply‑To` address. Replies will go to attacker‑controlled mailbox.
    2. Unsolicited payment‑notification lure with generic greeting inconsistent with known‑customer behaviour.
    3. Attachment with misleading filename pretending to be PDF receipt, actual file is RAR archive.
    4. Sending‑IP belongs to generic hosting provider, not the supposed sender’s corporate mail infrastructure.
    5. DNS authentication records (SPF / DMARC) for the domain give further context for spoofing risk.
- This challenge completes the SOC‑Level 1 Phishing Analysis learning module.

## What I Learned
- **Reply‑To spoofing**: Attackers set From‑header to impersonate entity, but `Reply‑To` diverts replies to attacker‑controlled address. This is a high‑priority phishing red‑flag.
- Always cross‑check originating sending‑IP using whois; generic hosting providers sending business‑supposed mail is suspicious.
- Dig utility queries SPF / DMARC DNS‑TXT records directly from Linux command‑line for email‑authentication analysis.
- File‑name masquerading: attackers use misleading filenames to make archives/RAR look like harmless PDF documents. Always validate real file‑type via hash submission to VirusTotal, do not trust file extension in name.
- Real‑world SOC analyst workflow for user‑reported suspicious email: open eml in mail client → inspect raw source → extract header artifacts → perform DNS / whois enrichment → extract attachment → static sandbox analysis → compile red‑flag findings for SOC ticket / Five‑Ws report.

## Useful Notes
> Key lab commands
> - Open eml: Right‑click → Open With Other Application → Thunderbird
> - View raw source: `Ctrl + U` inside Thunderbird
> - IP ownership lookup: `whois <X‑Originating‑IP>`
> - Query SPF: `dig TXT mutawamarine.com`
> - Query DMARC: `dig TXT _dmarc.mutawamarine.com`
> - Compute file hash: `sha256sum SWT_#09674321____PDF__.CAB`
> - Submit hash to VirusTotal to discover real file‑type (RAR archive)
