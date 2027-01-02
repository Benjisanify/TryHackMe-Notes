# TryHackMe: Phishing Prevention
> Room URL: https://tryhackme.com/room/phishingemails4gkxh
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Email‑Security / Anti‑Phishing / SAL1 Prep

## Room Goal
Study email security defensive standards: **SPF, DKIM, DMARC, S/MIME**. Understand how these DNS‑based protocols prevent email spoofing and phishing. Inspect raw SMTP server responses from a lab VM, interpret authentication pass/fail results, and review organizational anti‑phishing defences (email gateways, security awareness training, technical controls). This is the final room of the Phishing Analysis module for the SOC Level 1 learning path.

## Prerequisites
- Completed the prior phishing rooms: Phishing Analysis Fundamentals, Phishing Emails in Action, Phishing Analysis Tools
- Understand email headers, spoofing concepts
- Deploy the lab VM for Task 6; inspect SMTP responses and sample email artifacts.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Previous rooms focused on *analysing* phishing after it arrives in user mailboxes. This room shifts to **prevention**: technical DNS‑based email authentication protocols and organizational safeguards that stop spoofed/phishing emails before reaching end‑users.
- Learning Objectives:
  - Understand SPF, DKIM, DMARC DNS records, purpose and validation outcomes
  - Learn S/MIME for end‑to‑end email signing & encryption
  - Interpret raw SMTP server authentication responses
  - Review enterprise‑wide anti‑phishing defensive layers
- Read introduction, mark task finished.

### Task 2 — Sender Policy Framework (SPF)
**SPF (Sender Policy Framework)**
- DNS TXT record published by a domain owner. Declares **which mail servers/IP addresses are authorized to send email on‑behalf of this domain**.
- How it works: Receiving mail server does a DNS lookup for sender’s domain SPF record. Checks if the connecting sending‑server IP is listed inside SPF record.
- SPF results:
  - `pass`: Sending IP is authorized
  - `fail`: IP explicitly not authorized
  - `softfail`: Not authorized but do not reject outright
  - `neutral`: No strong statement about permitted senders
  - `none`: No SPF record exists for domain
- Limitations of SPF:
  - Only validates **envelope‑sender (MAIL‑FROM)** address; **does not protect the visible `From:` display header**, can still be spoofed.
  - Breaks with email‑forwarding; when mail is forwarded to another mailbox original source‑IP changes → SPF may fail on forward destination.
> SPF cannot fully stop display‑name spoofing on its own; must pair with DMARC.
- Answer knowledge‑check questions about SPF outcomes; mark task done.

### Task 3 — DomainKeys Identified Mail (DKIM)
**DKIM (DomainKeys Identified Mail)**
- Uses **public‑key cryptography**. Domain owner adds private‑key digital signature to outgoing email. A corresponding public‑key is published as a DNS TXT record (`_domainkey` subdomain).
- Receiving server retrieves public key from DNS and verifies that email content (headers + body) was **not altered in‑transit**.
- Guarantees:
  1. Email originated from the legitimate domain owner
  2. Message content was not modified while in‑transit across mail relays
- DKIM validation results: `pass` / `fail`.
- Limitation: DKIM validates signature but **does not tell receiving server what action to take for failed messages**. Needs DMARC policy to enforce handling.
- Complete DKIM knowledge‑check questions; mark task complete.

### Task 4 — DMARC (Domain‑Based Message Authentication, Reporting and Conformance)
**DMARC = ties together SPF + DKIM**
- DNS TXT record on `_dmarc.yourdomain.com`. Tells receiving mail servers:
  1. Which authentication method(s) (SPF / DKIM) must pass for the visible `From:` header domain to align (“identifier alignment”)
  2. What enforcement policy to apply for messages that **fail authentication**:
     - `p=none`: Monitor only; deliver mail (no blocking, just collect reports)
     - `p=quarantine`: Put failing messages into spam/junk folder
     - `p=reject`: Reject / bounce the email entirely
  3. Where to send forensic aggregate reports (`rua`) and failure forensic reports (`ruf`) so domain owners can review spoofing attempts.

**Identifier Alignment (critical DMARC concept):**
- Strict alignment: Envelope‑from (SPF) or DKIM signing domain **must exactly match** the visible From‑header domain. Without alignment, even SPF/DKIM pass will trigger DMARC failure.
> Without DMARC, SPF/DKIM pass/fail results are not enforced for the visible display‑from address, spoofing is still possible.
- Answer DMARC policy‑based questions (`p=none`, `p=quarantine`, `p=reject`); mark task finished.

### Task 5 — S/MIME (Secure/Multipurpose Internet Mail Extensions)
S/MIME provides **end‑user level email security**, different from domain‑level SPF/DKIM/DMARC.
Two primary functions:
1. **Digital Signing**: Proves message came from the claimed sender and content has not been tampered. Uses personal user‑certificate.
2. **Email Encryption**: Encrypt email body and attachments; only intended recipient private‑key can decrypt content.
- Important distinction:
  - SPF/DKIM/DMARC: *Domain‑level anti‑spoofing*, runs between mail servers.
  - S/MIME: *End‑to‑end user‑level signing & encryption*, operated by email clients.
- Use‑case: High‑security business communications, sensitive confidential email exchange.
- Complete S/MIME questions; mark task done.

### Task 6 — Analyzing SMTP Responses
Lab VM required. Inspect raw SMTP session logs from mail server.
- When an email arrives, receiving SMTP server appends authentication results in the `Authentication‑Results` email header. This header shows pass/fail outcomes for SPF, DKIM, DMARC all in one place.
- Common values you will observe in lab samples:
  - `spf=pass`, `spf=fail`, `dkim=pass`, `dkim=fail`, `dmarc=pass`, `dmarc=fail`
- Lab workflow:
  1. Start VM, examine sample raw email source / SMTP response logs
  2. Locate `Authentication‑Results` header entries
  3. Identify pass/fail status for each protocol for given test messages
- Answer lab observation‑based questions; mark task complete.

### Task 7 — Inspecting Emails and Attachments
Even with strong domain‑authentication (SPF/DKIM/DMARC), threats still get through:
1. **Compromised legitimate mail‑accounts (BEC)**: Real user account is hacked; email is sent from valid authorized source → SPF/DKIM/DMARC all pass, message is fully authenticated but malicious. Protocols cannot stop BEC.
2. Malspam / phish from your own trusted third‑party SaaS vendors.
3. Legitimate‑sender email carrying malicious attachments or links.

> Key takeaway: SPF‑DKIM‑DMARC stop **domain spoofing**, but they **cannot defend against compromised internal accounts (BEC)**.
- Answer knowledge‑check questions on BEC limitation; mark task finished.

### Task 8 — How Organizations Stop Phishing
Multi‑layered enterprise anti‑phishing defensive stack:
1. **DNS‑level authentication**: SPF / DKIM / DMARC (prevent domain spoofing)
2. **Email Security Gateway / Secure Email Gateway (SEG)**: Cloud or on‑prem mail filter. Scans inbound mail for malicious links, attachments, URL‑reputation, heuristic phishing detection. Examples: Proofpoint, Mimecast.
3. **User Security Awareness Training**: Teach employees to spot phishing lures; simulated phishing campaigns for staff practice.
4. **Endpoint security**: EDR / AV to catch payloads if user accidentally opens malicious attachment.
5. **SOC processes**: User phishing‑reporting workflow for employees to submit suspicious emails for analyst triage.

> No single control is 100% effective; defence‑in‑depth / layered security model applies for email security.
- Answer questions for SEG purpose and layered defences; mark task done.

### Task 9 — Conclusion
- Recap:
  - SPF: DNS record defines authorized sending IPs for domain
  - DKIM: Cryptographic signature validates message integrity & origin
  - DMARC: Enforces alignment policy for SPF/DKIM, tells receivers to quarantine/reject spoofed mail, sends reports
  - S/MIME: Client‑side email signing and encryption for end‑to‑end security
  - Limitation: These protocols cannot mitigate BEC (compromised real accounts).
  - Organisations use layered controls: DNS auth + SEG gateways + user training + endpoint + SOC reporting workflow.
- This is the final room in the Phishing Analysis module of SOC Level 1 path. Reading‑only conclusion task; mark finished.

## What I Learned
- **SPF**: DNS record listing permitted sending IPs; limited by forwarding, only validates envelope‑from.
- **DKIM**: Cryptographic signature; validates email has not been altered in transit.
- **DMARC**: Requires identifier alignment between SPF/DKIM and visible From‑header; three enforcement modes `none / quarantine / reject` plus reporting.
- S/MIME is client‑side: user‑level signing and encryption; distinct from server‑side SPF/DKIM/DMARC.
- `Authentication‑Results` header aggregates all three protocol pass/fail outcomes for every inbound email.
- Critical limitation: SPF/DKIM/DMARC block domain spoofing but **cannot stop BEC from compromised valid mailboxes**; all authentication checks will pass on BEC messages.
- Enterprise anti‑phishing uses defence‑in‑depth: DNS authentication, Secure Email Gateways, awareness training, endpoint protection and SOC phishing‑reporting workflows.

## Useful Notes
> Protocol quick reference
| Protocol | Type | Core Purpose |
|---|---|---|
| SPF | DNS TXT | Authorized sending IP addresses for domain |
| DKIM | DNS TXT (_domainkey) | Cryptographic signature, message integrity |
| DMARC | DNS TXT (_dmarc) | Enforce alignment + set handling policy for failures |
| S/MIME | Client‑side | User‑level email signing & encryption |

> DMARC policy values:
> - `p=none`: Monitor only
> - `p=quarantine`: Junk / spam folder
> - `p=reject`: Fully reject message
