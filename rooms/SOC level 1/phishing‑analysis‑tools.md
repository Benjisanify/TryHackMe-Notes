# TryHackMe: Phishing Analysis Tools
> Room URL: https://tryhackme.com/room/phishingemails3tryoe
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Phishing‑Analysis / Threat‑Intel‑Tools / SAL1 Prep

## Room Goal
Learn practical SOC‑grade tooling for phishing email triage and investigation. Work with email header analyzers, inspect hyperlinks, use malware sandboxes (Any.Run / VirusTotal), and operate **PhishTool** for end‑to‑end `.eml` phishing artifact analysis. Deploy a VM with real malicious `.eml` samples; perform full case‑study analysis of 3 different phishing incidents (Netflix impersonation, fake payment‑update lure, malicious Excel exploit). Build real‑world SOC phishing‑investigation workflows.

## Prerequisites
- Completed **Phishing Analysis Fundamentals** and **Phishing Emails in Action**
- Knowledge of email headers, raw source inspection, defanging IOCs
- Deploy VM; malicious `.eml` samples located on desktop.
- PhishTool Community account required (free sign‑up for web portal)

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Prior rooms taught manual phishing analysis. This room introduces analyst tooling to speed‑up triage of user‑reported suspicious emails. Tools automate header parsing, URL extraction, attachment static/dynamic analysis, and produce shareable forensic reports for SOC tickets.
- Learning Objectives:
  - Identify and extract key artifacts from phishing emails
  - Use email header‑analysis utilities
  - Inspect email‑body hyperlinks manually
  - Work with malware sandboxes for attachment analysis
  - Master PhishTool for full `.eml` investigation
  - Complete three hands‑on phishing case‑studies from VM samples
- Read intro text, start target VM; mark task finished.

### Task 2 — Identifying Artifacts
When you receive a reported phishing email, first extract key artifacts for further investigation:
1. **Header artifacts**: Sender addresses, X‑Originating‑IP, Received‑paths, SPF/DKIM/DMARC results
2. **Body artifacts**: Hyperlinks / shortened URLs, tracking‑pixel image sources
3. **Attachment artifacts**: Filename, file‑type, hashes (MD5/SHA256), embedded URLs, encoded payloads

> Best practice: Immediately **defang** all extracted IOCs before documenting in SOC tickets/reports to prevent accidental clicks.
- Complete knowledge‑check questions; mark task done.

### Task 3 — Email Header Analysis
Manual header parsing can be slow and error‑prone. Use dedicated header‑analyzer tools to parse raw `.eml` source:
- Microsoft Message Header Analyzer (MHA): paste raw email source, auto‑parses received hops, originating IP, authentication‑results.
- Example scenario: look at typo‑squatted domain `capitai‑one[.]com` imitating legitimate `capitalone.com`.

Key output from header analyzers:
- Complete SMTP relay hop chain
- `X‑Originating‑IP` (source IP of sending host)
- SPF / DKIM / DMARC pass/fail status (tells you if email was spoof‑protected)
> Note: SPF/DKIM/DMARC failures are strong indicators of spoofed mail.
- Answer domain‑impersonation question; mark task complete.

### Task 4 — Email Body Analysis
How to safely extract hyperlink destinations from HTML email bodies:
1. Manual method: **Copy Link Location** (right‑click link/button without clicking it). Reveals true underlying URL behind button / link text.
> Never click links inside suspicious emails.
2. Tools: URL expanders for short‑links, inspect HTML source for hidden links and tracking‑pixel image URLs.

Important red‑flags in email‑body analysis:
- Links whose visible display‑text does **not** match actual target URL
- Obscured / shortened URLs
- Invisible tracking‑pixel `<img>` sources
- Mixed‑content / suspicious embedded objects
- Answer question for manual hyperlink extraction method; mark task finished.

### Task 5 — Malware Sandboxes
Sandboxes execute files in isolated virtual environment to observe malicious behaviour without infecting analyst host. Two primary analyst‑used sandboxes:

1. **VirusTotal**: Static analysis first (file‑hash lookup, AV scanner multi‑engine results); limited dynamic behaviour. Good for quick reputation check of attachments/hashes/URLs.
2. **Any.Run**: Full interactive dynamic malware sandbox. Executes the sample in a VM, captures process‑trees, network connections, file writes, registry changes, drops, and strings output.

Sandbox workflow for phishing attachments:
1. Extract attachment from `.eml` (static decode base64 first, do NOT open locally on analyst VM).
2. Submit file hash / file to sandbox.
3. Review analysis verdict, dropped files, network IOCs, executable strings, CVE exploit attempts.
> Example observation: Malicious Excel file attempting to exploit **CVE‑2017‑11882** (Microsoft Office Equation Editor vulnerability).
> Example: Extracted executable string `454326_PDF.exe` from attachment sample.
- Answer sandbox‑based knowledge‑check questions; mark task done.

### Task 6 — Using PhishTool
PhishTool is purpose‑built phishing‑analysis platform for SOC analysts; supports `.eml`, `.msg` uploads. Two editions:
- **Community (free)**: Manual upload of email files, parse headers, extract URLs/attachments, generate forensic reports (no enterprise integrations).
- **Enterprise**: In‑tray for user‑reported phish, Microsoft365 / Google‑Workspace integrations, user‑notification workflows, event‑management.

Core PhishTool tabs after uploading `.eml`:
1. **Headers**: SMTP hops, originating‑IP, X‑headers
2. **Received Lines**: Full mail relay path
3. **Security**: SPF / DKIM / DMARC authentication results
4. **Attachments**: Extract embedded attachments
5. **Message URLs**: All hyperlinks extracted from email‑body
6. **Preview**: Rendered view of what victim saw in inbox

Lab workflow:
1. Sign‑up for free PhishTool Community account.
2. Upload `.eml` sample file.
3. Navigate tabs, extract IOCs, inspect attachment strings output to find embedded EXE filename.
4. Generate exportable report for SOC case‑file documentation.
- Answer PhishTool‑based questions; mark task complete.

### Task 7 — Your Account Is on Hold (Case‑Study 1 — Netflix impersonation)
VM sample file: `Phish3Case1.eml` (Netflix account‑suspension phish with embedded PDF link lure).

Lab steps:
1. Copy `.eml` from VM desktop; upload to PhishTool.
2. Extract key artifacts:
    - Impersonated brand: Netflix
    - Real sender email address
    - X‑Originating‑IP (remember to defang)
    - Malicious domain‑of‑interest
    - Shortened phishing URL inside email body (defang output)
3. Review SPF/DKIM failure confirming spoofing attempt.
4. Document IOCs following Five‑Ws reporting style for SOC ticket.
- Answer all case‑study questions; mark task done.

### Task 8 — Update Payment Details (Case‑Study 2)
Second phishing case‑study, fake billing / payment‑update lure. Workflow repeats:
1. Load the second `.eml` sample file into PhishTool.
2. Parse headers for originating‑IP, authentication results.
3. Extract URLs from email‑body, identify lure mechanism.
4. Review attachment details, document all defanged IOCs.
- Answer scenario‑based questions; mark task complete.

### Task 9 — Excel Executable (Case‑Study 3 — Malicious Excel File)
Third case‑study: malicious `.xlsx` Excel attachment leveraging known Office vulnerability.
1. Load third `.eml` sample into PhishTool, extract attached Excel file.
2. Submit attachment sample to Any.Run sandbox.
3. Observe sandbox results: filename `CBJ200620039539.xlsx`, SHA256 hash, malicious outbound domains, CVE‑2017‑11882 exploit attempt.
4. Record all defanged malicious domains from sandbox output.
- Answer sandbox‑derived questions; mark task finished.

### Task 10 — Conclusion
- Recap SOC phishing‑analysis tool‑chain workflow:
  1. Extract artifacts (headers, links, attachments)
  2. Parse headers with header‑analyzer utilities
  3. Extract hyperlinks safely without clicking
  4. Sandbox attachments (VirusTotal / Any.Run) for static + dynamic analysis
  5. Use PhishTool for end‑to‑end `.eml` parsing, IOC‑extraction and report‑generation
  6. Defang all IOCs, document findings for SOC alert/ticket following Five‑Ws format
- Next module room: *Phishing Prevention*. Reading‑only conclusion task; mark finishedonly conclusion task; mark finished.

## What I Learned
- Artifact categories for phishing analysis: header artifacts, body artifacts, attachment artifacts. Always defang IOCs for documentation.
- Email header‑analyzers automate parsing complicated SMTP hop‑chains and SPF/DKIM/DMARC results.
- `Copy Link Location` is safe manual method to reveal true hyperlink destination without interacting with malicious site.
- Malware sandboxes (VirusTotal static, Any.Run dynamic) safely analyse suspicious attachments; uncover dropped executables, CVE exploit attempts and malicious network IOCs.
- PhishTool purpose‑built for SOC phishing triage; Community edition sufficient for manual `.eml` upload and forensic reporting; Enterprise adds mail‑platform integrations.
- Full real‑world SOC workflow for user‑reported phishing: extract → parse → sandbox → extract IOCs → defang → document in ticket → escalate if user compromise is suspected.

## Useful Notes
> Key tools reference
> - Microsoft Message Header Analyzer: parse raw email source
> - Copy Link Location: safely inspect hyperlink targets
> - VirusTotal: file‑hash reputation, multi‑AV static scan
> - Any.Run: interactive dynamic malware sandbox
> - PhishTool Community: free `.eml` phishing analysis and reporting
