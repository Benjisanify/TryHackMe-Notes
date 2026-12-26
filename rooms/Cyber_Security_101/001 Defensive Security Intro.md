# TryHackMe: Defensive Security Intro
> Room URL: https://tryhackme.com/room/defensivesecurityintro
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Defensive‑Security‑Fundamentals / SOC‑DFIR‑Malware‑Analysis‑Intro

## Room Goal
Beginner‑level introduction to defensive cybersecurity. Contrast offensive (Red Team) vs defensive (Blue Team) security. Cover core domains: SOC operations, threat intelligence, DFIR (Digital Forensics & Incident Response), malware‑analysis basics. Complete embedded browser‑based SIEM simulation exercise to practice triaging security alerts and retrieve a challenge flag. No VM required, uses built‑in "View Site" web simulation.

## Prerequisites
- Completed **Offensive Security Intro** room
- No prior cybersecurity experience required
- No deployable VM; interactive SIEM simulation via room page `View Site` button.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction to Defensive Security
- Room overview: Offensive security (Red Team / pen‑testing) finds vulnerabilities by exploiting systems. **Defensive security (Blue Team)** focuses on two primary missions:
  1. Prevent intrusions from happening
  2. Detect intrusions and perform proper response when breaches occur

Common defensive‑security day‑to‑day tasks:
- End‑user cybersecurity awareness training
- Asset inventory & documentation of organisation systems
- System patching & updating against known vulnerabilities
- Deploy preventative security hardware: firewalls, IPS (Intrusion‑Prevention‑System)
- Implement logging and monitoring to spot unauthorized activity

Introduce core sub‑fields that will be covered:
- SOC (Security Operations Center)
- Threat Intelligence
- DFIR (Digital Forensics and Incident Response)
- Malware Analysis
- Read intro text; mark task finished.

### Task 2 — Areas of Defensive Security
Two major defensive‑security domains: **SOC + Threat Intelligence** and **DFIR + Malware Analysis**

#### Security Operations Center (SOC)
SOC is a team of cybersecurity professionals monitoring organisation systems & networks for malicious events. SOC monitors for:
1. Unpatched system vulnerabilities
2. Security‑policy violations (e.g. employees leaking confidential data to public cloud storage)
3. Unauthorised account activity (stolen‑credential logins)
4. Network intrusions after initial compromise

**Threat Intelligence**: Collect and process data about real/potential adversaries. Learn attacker TTPs (Tactics, Techniques, Procedures) to build threat‑informed defences. Data sources include internal network logs and external threat forums. Output actionable recommendations for defenders.

#### DFIR (Digital Forensics and Incident Response)
1. **Digital Forensics**: Investigate digital evidence after security incidents. Analyse filesystem images, memory dumps, system logs, network logs to reconstruct what occurred during the attack.
2. **Incident Response**: Standardised process to handle cyber‑incidents (data‑breach, defacement, ransomware). Four core IR phases:
    1. **Preparation**: Train teams, build playbooks, deploy preventative safeguards
    2. **Detection and Analysis**: Detect alerts, assess incident severity
    3. **Containment, Eradication, Recovery**: Stop spread, remove threat, restore systems
    4. **Post‑Incident Activity**: Write final report, document lessons‑learned to prevent repeat incidents
3. **Malware Analysis**: Study malicious software. Two analysis approaches:
    - **Static Analysis**: Inspect malware files without executing the sample
    - **Dynamic Analysis**: Run malware inside isolated lab environment and observe runtime behaviour

Common malware types covered:
- Virus: Self‑replicating malicious code
- Trojan Horse: Disguised legitimate‑looking program hiding malicious functionality
- Ransomware: Encrypts victim files, demands ransom payment for decryption key
- Answer multi‑choice knowledge‑check questions; mark task complete.

### Task 3 — Practical Example of Defensive Security
Interactive browser‑based SIEM simulation (click **View Site** button).
Scenario: You act as SOC analyst for a bank, working with a SIEM platform that aggregates logs and generates security alerts.

Key concept: Not every SIEM alert equals a real compromise; analysts must triage each alert to separate benign noise from true‑positive malicious activity.
Example alert types shown in simulation:
- Multiple failed login attempts (can be user forgetting password OR brute‑force attack)
- Login from unusual new geographic location
- Suspicious binary file execution (masked with double‑extension trick e.g `image.jpg.exe`)

Lab workflow:
1. Open embedded SIEM simulation web page.
2. Work step‑wise through the queue of security alerts.
3. Perform triage and investigation for each alert.
4. Complete simulation and retrieve the `THM{...}` format challenge flag.
> Submit flag as task answer; mark task finished.

## What I Learned
- **Offensive (Red Team)**: Find & exploit vulnerabilities to improve security. **Defensive (Blue Team)**: Prevent, detect, respond to intrusions.
- Core defensive‑security operational tasks: user security training, asset management, patching, firewall/IPS deployment, logging‑monitoring.
- **SOC**: Central security monitoring team watching for vulnerabilities, policy violations, unauthorised access and intrusions.
- **Threat Intelligence**: Gather adversary data, study attacker TTPs to build threat‑informed defences.
- **DFIR breakdown**:
  - Digital forensics: examine disk images, memory dumps, logs for attack evidence.
  - Incident Response four‑phase lifecycle: Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post‑Incident Activity.
  - Malware analysis: static (no execution) vs dynamic (run in safe sandbox lab). Common malware families: virus, trojan, ransomware.
- SIEM systems aggregate logs and produce alerts. Alert triage is core SOC‑analyst skill; alerts can be false‑positives and require human investigation.

## Challenges & Observations
> - IR post‑incident phase is critical; organisations must learn lessons from breaches to avoid repeating same security failures.
> - Malware static analysis does not run the sample; dynamic analysis requires safe isolated lab environment.
> - SIEM alerts are just hints, not proof of compromise; every alert needs human triage and context.

## Useful Notes
> Quick reference definitions
| Term | Explanation |
|---|---|
| Blue Team | Defensive‑security team; prevent‑detect‑respond to intrusions |
| SOC | Security Operations Center; 24/7 security monitoring team |
| DFIR | Digital Forensics & Incident Response |
| IR four‑phases | Preparation, Detection & Analysis, Containment‑Eradication‑Recovery, Post‑Incident Activity |
| Static Malware Analysis | Inspect malware file without executing it |
| Dynamic Malware Analysis | Run malware inside isolated lab to observe behaviour |
| Ransomware | Encrypts victim files; demands ransom for decryption |

## Personal Takeaways
> This room establishes the foundational vocabulary for blue‑team cybersecurity work. It demonstrates that defence is not only deploying technical controls, but also monitoring, investigation, structured incident‑response processes and learning from past security events. The SIEM simulation gives a small preview of what a Tier‑1 SOC analyst’s daily alert‑triage workflow looks like.
