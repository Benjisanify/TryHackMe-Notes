# TryHackMe: Phishing Emails in Action
> Room URL: https://tryhackme.com/room/phishingemails2rytmuv
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Phishing‑Analysis / Email‑Forensics / SAL1 Prep

## Room Goal
Hands‑on practice analysing real‑world phishing email samples. Identify attacker lures, spoofed sender details, shortened URLs, tracking pixels, multi‑hop link redirection chains, credential‑harvesting portals and malicious attachments (Word `.dot` templates, malicious Excel `.xlsx`). Learn static‑analysis indicators without detonating payloads, and recognise common social‑engineering patterns used in modern phishing campaigns. No deployable VM, uses embedded email sample screenshots within the room.

## Prerequisites
- Completed **Phishing Analysis Fundamentals (`phishingemails1tryoe`)**
- Understand email headers, raw source inspection, defanging IOCs
- Know core phishing terminology: spoofing, spear‑phishing, BCC, credential harvesting

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Builds upon prior phishing fundamentals room. Review real phishing samples and spot subtle red‑flags that differentiate legitimate business email from phishing lures. Covers link obfuscation, tracking pixels, multi‑stage redirects and malicious attachments.
- Learning Objectives:
  - Recognise real‑world social‑engineering lures in phishing emails
  - Detect link manipulation, URL‑shorteners and tracking‑pixel abuse
  - Analyse credential‑harvesting fake login portals
  - Identify different types of malicious email attachments
- Confirm readiness and mark task finished.

### Task 2 — Cancel Your Order (PayPal impersonation)
**Phishing techniques used:**
1. Spoofed display‑name impersonating PayPal
2. URL shortening service to obfuscate final malicious destination
3. Branded HTML layout mimicking legitimate PayPal receipts

**Key observations:**
- Subject uses fake gift‑card purchase to create urgency.
- Display‑From reads `service@paypal.com` but real underlying sender address is `gibberish@sultanbogor.com`.
- No attachments; main lure is a clickable HTML button labelled `Cancel the order`.
- Shortened URLs hide true destination; tools like *WhereGoes* can expand short‑links safely without visiting the site.
- The merchant name is visible inside the email body as part of the fake transaction lure.

> Note: Never click buttons/links inside suspicious emails; investigate URL shorteners using external lookup tools.
- Answer task questions; mark task complete.

### Task 3 — Track Your Package (Shipping notification lure)
**Phishing techniques used:**
1. Spoofed display‑name “Distribution Center”
2. **Tracking pixels**: Invisible small embedded image (`Tracking.png`); notifies attacker server when recipient opens the email (confirms active valid email address for further spam/phishing campaigns).
3. Link manipulation: Hyperlink text shows fake tracking‑number, points to malicious root domain.

**Key observations:**
- Email providers (Yahoo / Gmail) auto‑block remote images by default to defeat tracking‑pixel callbacks.
- Cannot rely only on hovering over links for analysis; inspect raw HTML source to uncover real target URLs.
- Extract the root domain from hyperlink source and remember to **defang** it for documentation.
- The malicious root domain for this sample: `devret[.]xyz`.
- Answer observation‑based questions; mark task finished.

### Task 4 — Download Document Here (Multi‑stage credential harvest)
**Phishing techniques used:**
1. Artificial urgency (document download link expires same‑day)
2. Brand‑stacking impersonation: Citrix → OneDrive → Adobe fake landing‑pages
3. Multi‑hop URL redirection chain to evade basic email‑filter rules
4. Fake login portal for credential‑harvesting

**Key observations:**
- Lure pretends to deliver an incoming fax document via Citrix Files.
- Clicking the download‑button redirects through multiple fake branded landing‑pages.
- Final page is a fake Outlook‑style login portal. Any entered usernames/passwords get sent straight to the attacker; after input the victim receives generic “Invalid Credentials” error message.
- Modern AI‑generated phishing reduces spelling‑mistake red‑flags; you cannot rely only on typos for detection.
> Term: **Credential harvesting** — attacker‑controlled fake portal to steal user login credentials.
- Answer task questions; mark task complete.

### Task 5 — Your Account Is on Hold (Netflix impersonation with PDF attachment)
**Phishing techniques used:**
1. Spoofed display‑name “Netllx billing” (misspelled brand name)
2. Urgency: “Account suspended / on hold” notification
3. HTML template mimicking Netflix billing communications
4. Malicious PDF attachment embedding malicious hyperlink

**Key observations:**
- Real sender email is hidden behind spoofed display‑name.
- Victim is instructed to open the attached PDF and click embedded `Update Payment Account` hyperlink.
- PDF link points to non‑Netflix malicious external URL.
- Mixed red‑flags: misspelled brand name (`Netllx`), odd phone‑number formatting, partial reuse of real‑Netflix help‑center text for credibility.
> Recommended user action for real‑world: Forward suspicious Netflix‑impersonation emails to `phishing@netflix.com`.
- Answer task questions; mark task done.

### Task 6 — Your Recent Purchase (Apple impersonation with .dot Word template)
**Phishing techniques used:**
1. Spoofed display‑name “Apple Support”
2. Recipient is added via **BCC (Blind Carbon Copy)**; hides full target recipient list.
3. Urgency lure: “Unauthorised purchase — Action Required”.
4. Malicious `.dot` Microsoft Word Template attachment; email body itself is completely blank.

**Key observations:**
- Blank email body is a major red‑flag; all malicious functionality lives inside the Word‑template attachment.
- Inside the `.dot` file is an embedded large image; clicking triggers redirect to phishing URL containing apple‑related keywords to appear legitimate.
> BCC = Blind Carbon Copy; recipients in BCC field remain hidden from all other mail recipients.
- Answer questions for BCC definition and attachment file‑extension; mark task complete.

### Task 7 — Scheduled Shipment (DHL impersonation with malicious Excel)
**Phishing techniques used:**
1. Spoofed “DHL Express” display‑name
2. Brand‑impersonation HTML for shipping‑invoice lure
3. Malicious `.xlsx` Excel spreadsheet attachment

**Key observations:**
- Excel document contains conflicting geographic clues (German sending domain, Indian address, Mandarin text inside document) — strong legitimacy red‑flag.
- Clicking hyperlink inside Excel triggers download and execution of malicious executable `regasms.exe`.
- If payload runs successfully attacker can achieve: persistence, data exfiltration, ransomware deployment.
- In lab environment the executable triggers a Windows system error preventing full compromise.
- Answer question for executable filename (`regasms.exe`); mark task finished.

### Task 8 — Conclusion
- Recap: Multiple real‑phishing lures demonstrate varied attacker strategies: URL‑shorteners, tracking pixels, multi‑hop redirect‑chains, fake credential portals, and different malicious attachment types (PDF, Word `.dot`, Excel `.xlsx`).
- Red‑flags summary: spoofed display‑names, urgency pressure, strange attachments, conflicting geographic / brand‑details, blank email‑body with only an attachment.
- Next rooms in phishing‑analysis module: *Phishing Analysis Tools*, *Phishing Prevention*. Reading‑only task; mark finished.

## What I Learned
- Tracking‑pixel (invisible image) abuse lets attackers confirm that an email address is active; major mail‑providers block remote images by‑default as mitigation.
- URL shorteners and multi‑stage redirect‑chains hide the final malicious destination; use safe online expand‑tools — do not click links directly.
- **Credential harvesting**: fake login‑pages capture user credentials; generic “invalid credentials” error after submission is classic tell‑tale sign.
- Varieties of malicious attachments: PDF (embedded links), Word `.dot` templates, malicious `.xlsx` Excel files that trigger EXE downloads.
- BCC field is abused by mass‑phishing campaigns to hide full recipient lists.
- AI‑generated phishing reduces spelling‑error red‑flags; defenders must rely on header analysis, source‑code inspection and IOC extraction instead of typos.
- Defanging URLs / domains is mandatory when documenting phishing IOCs for SOC tickets.

## Useful Notes
> Key terms recap
> - Tracking pixel: Invisible embedded image to confirm email open events for attackers
> - Credential harvesting: Fake login‑portal stealing user credentials
> - BCC: Blind Carbon Copy (hidden recipients)
> - `.dot` = Microsoft Word Template file extension
