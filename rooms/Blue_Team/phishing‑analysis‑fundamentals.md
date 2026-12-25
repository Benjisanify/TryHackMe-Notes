# TryHackMe: Phishing Analysis Fundamentals
> Room URL: https://tryhackme.com/room/phishingemails1tryoe
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Phishing‑Analysis / Email‑Forensics / SAL1 Prep

## Room Goal
Learn email internals and phishing analysis for SOC Tier‑1 analysts. Break down email address structure, email delivery protocols (SMTP / POP3 / IMAP), inspect raw email headers, parse HTML email bodies, decode base64 attachments, recognise different phishing variants and red‑flags. Use a VM with Thunderbird email client and real `.eml` phishing samples for hands‑on static analysis practice.

## Prerequisites
- Basic SOC social‑engineering knowledge (completed *Humans as Attack Vectors*)
- VM deployment; email samples stored inside `Email Samples` folder on desktop
- Tools on VM: Thunderbird email client, CyberChef for base64 decoding

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Phishing / malspam are the most common initial‑access vector for breaches. As a SOC analyst you will regularly investigate suspicious reported emails. You will examine raw email artifacts to separate benign vs malicious messages and extract IOCs for threat‑intelligence.
- Learning Objectives:
  - Understand email address structure & email delivery protocols
  - Analyse raw email headers and extract critical metadata (X‑Originating‑IP, Reply‑To etc.)
  - Inspect HTML email body source and reconstruct base64‑encoded attachments
  - Differentiate phishing, spear‑phishing, whaling, smishing, vishing
  - Identify common phishing email red‑flags and practice safe analysis / defanging IOCs
- Read intro text, start the target VM; mark task finished.

### Task 2 — The Email Address
- Email invented in 1970s on ARPANET by Ray Tomlinson; the `@` symbol splits username and domain.
- Email address anatomy:
  1. **Username**: Name of the recipient’s mailbox
  2. **@ separator**: Splits user from mail domain
  3. **Domain**: Identifies destination mail server
- Analogy: Domain = building / street; username = individual person/mailbox.
- Example: `hatsalesman@tryhatme.com` → username: `hatsalesman`, domain: `tryhatme.com`
- Complete knowledge‑check questions; mark task done.

### Task 3 — Email Delivery
Three core email protocols:
1. **SMTP (Simple Mail Transfer Protocol)**: Sends / relays email from client to mail‑server. Secure variant port 465.
2. **POP3 (Post Office Protocol v3)**: Downloads emails to single local device; emails usually removed from server after download. Secure port 995.
3. **IMAP (Internet Message Access Protocol)**: Keeps mail stored on server; syncs messages across multiple devices (phone, laptop). Secure port 993.

**Simplified email delivery workflow:**
1. Sender email‑client submits message to their mail‑server via SMTP
2. Sending server uses DNS MX‑record lookup to find recipient’s mail‑server
3. Email is transmitted over internet to destination mail‑server
4. Recipient’s mail‑client connects (POP3 / IMAP) to retrieve / sync messages.

- Answer protocol‑based questions (SMTP sends email, DNS for MX lookup, IMAP for multi‑device access); mark task complete.

### Task 4 — Email Headers
An email is composed of **Header (metadata)** + **Body (message content)**.

Important header fields:
- `From`: Displayed sender address (easily spoofed)
- `To`: Recipient address
- `Reply‑To` / `Return‑Path`: Where replies will be delivered (common phishing spoof vector)
- `Subject`: Email subject line
- `Date`: Message send timestamp
- `X‑Originating‑Ip`: Public IP address of the original sending host (high‑value IOC for phishing analysis)
- `Authentication‑Results`: Shows SPF / DKIM / DMARC validation outcomes

Lab workflow:
1. On VM open `Email Samples/email1.eml` in Thunderbird
2. View raw source: `View → Message Source` or shortcut `Ctrl+U`
3. Extract subject line and `X‑Originating‑Ip` from raw source view
> Important note: Visible “From” field in inbox can be spoofed — always check raw source headers for real metadata.
- Answer observation‑based questions; mark task finished.

### Task 5 — Email Body
Email body formats: Plain‑text or HTML. HTML emails embed images, hyperlinks, styling. Thunderbird blocks remote images by default for safety.

**Attachments in raw email source:**
Attachments are base64 encoded inside the email source; three key content headers:
1. `Content‑Type`: Declares what file type this payload is (example: `application/pdf`)
2. `Content‑Disposition`: Marks item as attachment + specifies filename
3. `Content‑Transfer‑Encoding`: Shows encoding (usually `base64`)

Lab workflow:
1. Inspect raw HTML source of email body to see hidden links / embedded images
2. Open `email2.txt`; isolate the base64 block for the attachment
3. Decode base64 payload: use CyberChef (`From Base64`) OR Linux terminal `base64 -d` to reconstruct original PDF file
4. Open decoded PDF to retrieve hidden flag value.

> Safe practice: Never double‑click attachments from suspicious emails; decode and inspect statically first.
- Answer questions about attachment `Content‑Type`, filename and decoded flag; mark task done.

### Task 6 — Types of Phishing
List of social‑engineering email attack categories:
1. **Spam / Malspam**: Bulk unsolicited email; malspam carries malicious content.
2. **Phishing**: Mass‑impersonation of trusted organisations to steal data / credentials.
3. **Spear‑Phishing**: Highly targeted phishing for specific person / company, uses OSINT personal details.
4. **Whaling**: Sub‑set of spear‑phishing targeting C‑suite executives (CEO / CFO).
5. **Smishing**: Phishing delivered over SMS / text‑message.
6. **Vishing**: Voice‑call phone‑based phishing.

**Common phishing email red‑flags:**
- Spoofed `From` display‑name (impersonating trusted brand)
- Urgent / threatening subject lines (“account will be locked”)
- Brand logo / styling copied to mimic legitimate organisations
- Grammatical errors / awkward phrasing (AI‑generated phishing reduces this indicator)
- Generic greeting like “Dear Customer” without personal name
- Obscured / shortened hyperlinks hiding real destination URL
- Suspicious attachments (double extensions e.g. `invoice.pdf.exe`)

**Defanging IOCs:** Safety procedure for analysts to make URLs / emails non‑clickable for documentation / reports.
- Original: `http://example‑bad.com`
- Defanged: `hxxp[://]example‑bad[.]com`

Lab workflow:
1. Open sample `email3.eml` in Thunderbird
2. Inspect raw source; identify spoofed organisation, sender address, defang the `X‑Originating‑Ip` and review `Authentication‑Results` header.
> BEC (Business Email Compromise): Compromise legitimate internal email account to send fraudulent messages from trusted internal addresses.
- Complete all scenario‑based questions; mark task complete.

### Task 7 — Conclusion
- Recap email fundamentals: address structure, SMTP/POP3/IMAP protocols, DNS MX lookups.
- Raw email source (`Ctrl+U`) is your primary analysis tool; visible inbox view can be spoofed.
- Attachments are often base64 encoded inside eml source; decode statically before opening.
- Multiple phishing variants exist; learn red‑flags and always defang URLs/IOCs for safe documentation.
- BEC attacks abuse real compromised mailboxes, extra‑high risk for organisations.
- Next rooms in phishing analysis module: *Phishing Emails in Action*, *Phishing Analysis Tools*, *Phishing Prevention*.
- Reading‑only conclusion; mark task finished.

## What I Learned
- Email components: username@domain; SMTP sends mail; POP3 single‑device download; IMAP multi‑device sync.
> Secure ports: SMTP 465, IMAP 993, POP3 995.
- The visible inbox “From” field is trivial to spoof; raw email source headers (`X‑Originating‑Ip`, `Return‑Path`) give real forensic evidence.
- Attachments inside `.eml` files are stored as base64 blocks; decode with CyberChef / `base64` utility for static analysis without executing files.
- Phishing categories: phishing, spear‑phishing, whaling, smishing, vishing, malspam, BEC.
- Defanging URLs and IOCs prevents accidental clicks when documenting phishing artifacts for SOC tickets/reports.
- SOC Tier‑1 workflow for reported phishing: examine raw source → extract IOCs → defang artifacts → document findings in Five‑Ws report → escalate if user compromise suspected.

## Useful Notes
> VM key actions
> - Open raw email source: `Ctrl + U` (Thunderbird shortcut)
> - Base64 decode option 1 (CyberChef): `From Base64` recipe
> - Base64 decode option 2 (Linux CLI): `base64 -d input.txt > output.pdf`
> - Defanging syntax example: `hxxp[://]domain[.]tld`
