# TryHackMe: Systems as Attack Vectors
> Room URL: https://tryhackme.com/room/systemsattackvectors
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Vulnerabilities & Misconfigurations

## Room Goal
Shift focus from human‑focused attack vectors to **system‑level attack vectors**. Learn how threat actors target vulnerable software and system misconfigurations. Differentiate between vulnerabilities vs misconfigurations, review real‑world attack examples, and complete two browser‑based SOC‑style simulation scenarios. No lab VM required; uses embedded web‑site challenges.

## Prerequisites
- Completed *Junior Security Analyst Intro*
- Completed *Humans as Attack Vectors*
- Task 6 includes interactive web simulation; click **View Site** to launch the challenge environment.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Attackers target not only people but also computing systems (servers, endpoints, network appliances, cloud resources).
- Review learning objectives:
  - Understand what constitutes a system‑based attack vector
  - Examine real‑world attacks exploiting systems
  - Practise analysis and remediation in two hands‑on simulation scenarios
- Read introductory text and mark task finished.

### Task 2 — Definition of System
- Define “systems” in cybersecurity context: endpoints, servers, network devices, cloud infrastructure, applications and supporting services that store or process organisational data.
- Understand why systems are high‑value targets: they hold databases, user credentials, business logic and sensitive company data.
- Learn how SOC analysts monitor these assets for signs of compromise.
- Complete knowledge‑check questions and mark task done.

### Task 3 — Attacks on Systems
- Explore common real‑world attack types that target systems:
  - Exploiting known software flaws to gain initial access
  - Leveraging poor system settings to access data
  - Ransomware encrypting system data for extortion
  - Data breaches stealing information from compromised servers
- Review how adversaries combine system‑based attacks together with social‑engineering (human‑vector) techniques to build full attack chains.
- Understand the SOC’s role: detect alerts originating from compromised systems, investigate indicators, and drive remediation.
- Answer task questions and mark as complete.

### Task 4 — Vulnerabilities
- Definition: A **vulnerability** is a flaw or bug within software code created by developers.
- Key terms:
  - **CVE ID**: Public identifier assigned to known security vulnerabilities.
  - **CVSS Score**: Numerical scoring system communicating severity (Critical / High / Medium / Low).
- Real‑world example: Exploiting unpatched CVE vulnerabilities against internet‑facing services.
- Defensive actions for vulnerabilities (SOC / IT workflow):
  1. Identify vulnerable assets via scanning
  2. Apply official vendor patches
  3. Temporary mitigations if patching cannot happen immediately
  4. Block known‑exploit activity via firewall / IPS rules
- Complete task questions, mark task finished.

### Task 5 — Misconfigurations
- Definition: A **misconfiguration** is an unsafe setting of otherwise bug‑free software. Not a code bug — human error during deployment or administration.
- Common misconfiguration examples:
  - Default passwords left unchanged
  - Over‑permissive file/folder permissions
  - Exposed debug/admin interfaces on production systems
  - Overly open cloud storage buckets
  - Unneeded services left enabled and exposed to internet
- Mitigation strategies:
  - System hardening checklists
  - Principle of least‑privilege
  - Configuration audits & periodic security reviews
  - Training for system administrators
- Complete knowledge‑check questions and mark task done.

### Task 6 — Practice
Two separate interactive web‑based challenge simulations:
1. Click green **View Site** button to launch the practice webpage.
2. First scenario: **Systems at Risk** — analyse a given system report, distinguish issues as either vulnerability or misconfiguration. Complete scenario objectives to receive challenge flag (no raw flag stored in notes).
3. Second scenario: **Remediation Plan** — given compromised‑system case study, create the correct prioritised remediation plan for the security issues found. Complete simulation for second challenge flag.
4. Submit answers back in TryHackMe task page and mark task complete.

### Task 7 — Conclusion
- Recap key distinctions: **Vulnerability = software‑code bug; Misconfiguration = unsafe system settings**.
- Reminder for SOC workflow: analysts will triage alerts coming from systems affected by both vulnerability and misconfiguration issues.
- Reading‑only task with no questions.

## What I Learned
- Attack chains often mix human attack vectors (phishing) and system attack vectors (vulnerabilities / misconfigurations).
- Vulnerabilities are flaws inside software code tracked by CVE identifiers; misconfigurations are unsafe admin‑set options.
- Patching fixes vulnerabilities; hardening / auditing fixes misconfigurations. The two require different remediation workflows.
- Even bug‑free secure software becomes dangerous if poorly configured.
- As a SOC Tier‑1 analyst, I need to tell the difference between vulnerability‑driven events and misconfiguration‑driven events when triaging alerts.
