# TryHackMe: Snapped Phish‑ing Line
> Room URL: https://tryhackme.com/room/snappedphishingline
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Phishing‑Analysis / Incident‑Challenge / SAL1 Prep

## Room Goal
Phishing‑module capstone incident‑response challenge. You work for SwiftSpend Financial. Multiple employees report suspicious emails; several staff already submitted credentials to a phishing site. Investigate a real‑world‑style phishing campaign: analyse multiple `.eml` samples, extract malicious HTML attachments, follow redirect‑chains, retrieve and unpack a live phishing‑kit, examine PHP source‑code to find adversary contact addresses and IOCs. Premium‑only deployable‑VM lab.

## Prerequisites
- Completed prior phishing‑analysis rooms: Fundamentals, Emails in Action, Analysis Tools, Phishing Prevention, The Greenholt Phish
- Skills: `.eml` analysis, Thunderbird, CyberChef, Linux CLI (`grep`, unzip), inspect HTML/PHP source‑code, IOC extraction & defanging
- Deploy VM; phishing email samples stored in `phish‑emails` folder on desktop.
> Warning: Artifacts are based on real‑world phishing material; **only interact inside isolated lab VM**.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — A Series of Suspicious Emails (Single main challenge task)
**Scenario**: Multiple SwiftSpend Financial employees receive messages pretending to be “Group Marketing Online”. Some users clicked links/attachments and leaked credentials. Your SOC‑analyst assignment: map the full campaign and extract adversary artifacts.

**Lab workflow steps**:
1. Start lab VM, open desktop `phish‑emails` directory. Contains five distinct `.eml` phishing samples.
2. Open each `.eml` inside Thunderbird (or inspect raw source via `Ctrl+U`):
    - Four emails contain an HTML attachment named `Direct Credit Advice.html`.
    - One email sent to **William McClean** includes a PDF attachment (`Quote.pdf`).
    - Common sender address for the campaign: `Accounts.Payable@groupmarketingonline.icu`.
3. Inspect the `.eml` sent to Zoe Duncan. Extract the embedded HTML attachment.
4. Open HTML attachment; locate the malicious redirect URL pointing to the external phishing host `kennaroads.buzz`.
5. Use browser inside isolated VM to visit the URL; it renders a fake Microsoft 365 login portal (credential‑harvest page).
6. Retrieve the `Update365.zip` phishing‑kit archive hosted on the malicious web‑server.
7. Unzip the phishing‑kit source files. Navigate to path `Update365/office365/Validation/submit.php`.
    - This PHP script receives credentials victims submit on the fake login page. It collects username, password, victim IP, user‑agent and emails the stolen data to the attacker’s mailbox.
    - The adversary’s credential‑collection email address is visible in the PHP source code.
8. Recursively search all kit source‑files (`grep -r` command) to uncover other hard‑coded adversary email addresses (including a Gmail address).
9. Use CyberChef for auxiliary tasks: decode strings, extract IOCs, defang URLs/domains for SOC‑reporting.
10. Compile all campaign artifacts: sender email, recipient list, malicious domain, phishing‑kit IOCs, multiple adversary email‑addresses. Answer all challenge questions to complete the room.

**Key artifacts uncovered in investigation**:
- Campaign sending address: `Accounts.Payable@groupmarketingonline.icu`
- PDF attachment recipient: William McClean
- Malicious phishing domain: `kennaroads.buzz`
- Phishing kit archive: `Update365.zip`
- Credential‑dump receiving mailbox (from `submit.php`): `m3npat@yandex.com`
- Additional hard‑coded adversary Gmail address inside kit source‑code: `jamestanner2299@gmail.com`

> Important operational note: All investigation must stay within isolated VM. Do not open these artifacts on your host operating‑system.
- Answer all challenge questions, mark task finished.

### Task 2 — Conclusion (implicit wrap‑up)
- Recap of the incident‑investigation workflow:
    1. Gather reported `.eml` samples from affected employees
    2. Parse email headers and extract attachments
    3. Inspect HTML/embedded links to identify external malicious infrastructure
    4. Retrieve phishing‑kit payload from attacker’s web‑server (inside safe VM environment)
    5. Review source‑code of phishing‑kit to uncover adversary contact‑details and additional IOCs
    6. Compile all indicators for SOC ticket / threat‑intel feeds
- This completes the full TryHackMe Phishing Analysis learning module.

## What I Learned
- Real‑world phishing‑campaigns can use mixed lure‑types (HTML attachments for most targets, PDF attachment for one victim in same campaign).
- HTML attachments inside `.eml` can contain redirect‑links leading to external credential‑harvest sites.
- Phishing‑kits are full web‑application source‑code archives; PHP backend files like `submit.php` reveal where attackers exfiltrate stolen user credentials.
- Recursive `grep‑r` is extremely useful for bulk searching across many source‑code files in a phishing‑kit.
- Investigation best‑practice: Real‑world phishing artifacts must be handled only inside isolated analysis‑VMs; never open suspicious attachments on host OS.
- End‑to‑end SOC incident workflow for multi‑user phishing outbreak: collect reported eml samples → extract artifacts → trace attacker infrastructure → unpack phishing‑kit → extract full set of IOCs for detection‑rules / block‑lists.

## Useful Notes
> Key lab commands & tools
> - Open eml: Thunderbird; raw‑source `Ctrl+U`
> - Recursive file search: `grep -r "search‑term" target_directory/`
> - Unzip archive: `unzip Update365.zip`
> - CyberChef: decode, extract, defang IOCs
> - Critical file: `Update365/office365/Validation/submit.php`
