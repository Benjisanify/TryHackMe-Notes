# TryHackMe: Introduction to SIEM
> Room URL: [https://tryhackme.com/room/introtosiem](https://tryhackme.com/room/introtosiem)
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / SIEM‑Fundamentals‑Log‑Sources‑Normalization‑Correlation‑Alert‑Analysis‑Static‑Lab
> Status: ✅ Completed

## Room Goal
Learn core **SIEM (Security Information and Event Management)** fundamentals. Understand different log‑source categories, problems caused by scattered isolated logs, key SIEM capabilities: centralized collection, log normalization, log correlation, real‑time alerting, dashboards. Study log ingestion techniques, detection‑rule logic, true‑positive / false‑positive alert triage. Complete built‑in static browser‑based SIEM simulation lab and retrieve challenge flag. Builds on `Logs Fundamentals` and `SOC Fundamentals`.

## Prerequisites
- Completed **Defensive Security Intro**, **SOC Fundamentals**, **Logs Fundamentals**
- Lab: Built‑in split‑view static simulation site; **no deployable VM required**.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: SIEM is primary tool used daily by SOC analysts. It ingests logs from heterogeneous network assets and enables threat‑detection and incident investigations.
- Learning Objectives:
  - Differentiate log‑source categories (host‑centric / network‑centric)
  - Understand pain‑points when working with scattered isolated logs
  - Understand purpose and core features of SIEM
  - Learn log‑source ingestion methods
  - Understand detection‑rules workflow and alert analysis
> Question answer: **Security Information and Event Management**
- Read introduction; mark task completed.

### Task 2 — Logs Everywhere, Answers Nowhere
Two major log‑source classes:
1. **Host‑Centric**: Events originating *inside individual host* (user auth, file‑access, process execution, Windows registry edits, PowerShell activity).
2. **Network‑Centric**: Events from network‑level communication (VPN connections, SSH, FTP, web‑traffic, firewall / IDS‑IPS logs).

Problems if logs remain scattered across individual devices:
1. **Many disjoint log‑sources**: Massive volume of events generated every second.
2. **No centralisation**: Must manually RDP / SSH into every machine for investigation, very slow during incidents.
3. **Limited context**: One single log entry often tells incomplete story; you need cross‑source correlation to spot threats.
4. **Impossible manual analysis**: Human cannot process huge log volumes manually.
5. **Mismatched log‑formats**: Every device outputs logs in different native formats.

> Knowledge‑check answers:
> 1. Registry‑activity → `host‑centric`
> 2. VPN‑activity → `network‑centric`
- Review log‑source categories & challenges; mark task completed.

### Task 3 — Why SIEM?
**SIEM solves above pain‑points by collecting, normalising, correlating logs and firing security alerts based on detection‑rules.**

#### Core SIEM Features
1. **Centralized Log Collection**: Pull logs from endpoints, servers, firewalls via agents, APIs, collectors; no need to log‑in to individual machines.
2. **Normalization / Parsing**: Convert logs from many disparate raw formats into unified consistent field‑based structure. Parsing = split raw log into named fields; Normalization = standardise across all sources.
3. **Log Correlation**: Link together separate log‑entries from different sources to uncover malicious patterns that individual logs would hide.
> Example: VPN login from unknown IP + unusual file‑access + powershell execution + outbound connection → potential data‑exfiltration indicator.
4. **Real‑Time Alerting**: Detection‑rules evaluate normalized log‑fields; trigger alerts when rule‑conditions match. You can use default rules or write custom organisation‑specific rules.
5. **Dashboards & Reporting**: Visual summaries; failed‑login counts, alert summaries, ingestion statistics, top visited domains etc.
> Additional capabilities: threat‑intel feed integration, long‑term data retention, powerful search functions.
- Study SIEM capabilities; mark task completed.

### Task 4 — Log Sources and Ingestion
Common log sources and their typical storage locations:
1. **Windows**: Event‑Viewer (`eventvwr.msc`); audit policies decide what events get logged; events forwarded to SIEM via agents / subscriptions. Key event‑IDs like 4624,4625,104,4688.
2. **Linux**:
    - Apache2 logs: `/var/log/apache2/` (Debian/Ubuntu)
    - httpd logs: `/var/log/httpd/` (RHEL / CentOS)
    - `/var/log/auth.log` auth events, `/var/log/cron` cron‑job logs.
3. **Web‑Servers**: Apache / Nginx access‑ & error‑logs contain full HTTP request metadata.

#### SIEM Log‑Ingestion Mechanisms
1. **Agent / Forwarder**: Lightweight software installed locally on endpoint to collect & forward logs (Splunk Universal Forwarder).
2. **Syslog**: Standard network‑protocol for real‑time log forwarding.
3. **Manual Upload**: Import static offline log‑files for retrospective analysis.
4. **Port‑Forwarding**: SIEM listens on network‑port for incoming log streams.

> Knowledge‑check answer: Linux HTTP logs location: `/var/log/httpd`
- Understand log‑sources and ingestion workflows; mark task completed.

### Task 5 — Alerting Process and Analysis
**Detection‑Rules**: Logical condition statements which run against normalized log‑fields; produce alerts when conditions satisfied.

Rule examples:
1. 5 failed logins within 10 seconds → alert for brute‑force attempt
2. Windows EventID `104` → alert: *Event‑log was cleared* (attackers often clear logs to erase traces)
3. EventID `4688` (new process created) + process name contains `whoami` → alert for suspicious command‑execution.

#### Alert Investigation Workflow
1. Alert fires from matching detection‑rule.
2. Analyst reviews associated raw events and rule‑conditions.
3. Classify alert:
    - **False‑Positive**: Alert triggered, activity is benign → tune detection‑rule to reduce noise.
    - **True‑Positive**: Confirmed malicious activity → escalate for incident‑response (isolate host, block IP etc).

> Knowledge‑check answers:
> 1. Event‑ID when logs are cleared: `104`
> 2. Alert type needing tuning: `False Positive`
- Learn detection‑rules and alert triage workflow; mark task completed.

### Task 6 — Lab Work (Static SIEM Simulation)
Open lab with `View Site` split‑view button.

Lab scenario: Press `Start Suspicious Activity` to generate simulated malicious miner process execution inside the simulated SIEM environment.

Lab answers:
1. Process triggering alert: **`cudominer.exe`**
2. Responsible user: **`chris`**
3. Suspect hostname: **`HR_02`**
4. Rule matching keyword: **`miner`**
5. Alert classification: **True Positive**
6. Final flag: **`THM{000_SIEM_INTRO}`**

> Lab takeaway: Practice triaging an alert, inspect event fields, classify true‑positive, perform correct containment action to retrieve flag.
- Complete simulation lab & capture flag; mark task completed.

### Task 7 — Conclusion
Recap:
- SIEM = Security Information and Event Management, core SOC analyst platform.
- Log‑sources split into host‑centric and network‑centric.
- Pain‑points of scattered raw logs → SIEM solves these via central collection, parsing/normalization, cross‑source correlation, real‑time alerting and dashboards.
- Multiple log‑ingestion options: agents, syslog, manual upload, port‑forwarding.
- Detection‑rules run against normalized log‑fields; alerts are either true‑positive or false‑positive (false‑positives require rule tuning).
- Completed static SIEM simulation lab to triage miner malware alert and retrieve flag.
> Further recommended rooms: Splunk‑The‑Basics, Investigating‑with‑Splunk, Investigating‑with‑ELK.
- Reading‑only conclusion task; mark task completed.

## What I Learned
- **SIEM (Security Information and Event Management)** is SOC‑analyst primary platform for security monitoring & investigation.
- Two main log‑source groups:
  - Host‑centric: events happening *on the host* (registry, process‑execution, local authentication).
  - Network‑centric: network‑communication events (VPN, firewall, web‑traffic, SSH).
- Without SIEM: logs scattered, inconsistent formats, hard to correlate events, manual investigation impractical under high log‑volume.
- Core SIEM functions:
  1. Centralized log collection from heterogeneous assets.
  2. **Parsing & Normalization**: convert diverse raw‑log formats into consistent field‑structured data (prerequisite for detection‑rules).
  3. **Correlation**: join events from different log‑sources to spot threats invisible in single log‑entry.
  4. Real‑time alerting driven by detection‑rules.
  5. Dashboards for high‑level visual summaries.
- Ingestion methods: agents/forwarders, syslog protocol, manual offline upload, port‑forwarding.
- Windows Event ID `104` = event‑log cleared (attacker anti‑forensics behaviour); Event ID `4688` tracks new process creation.
- Alert classification:
  - **True‑Positive**: genuine malicious activity, trigger incident‑response actions.
  - **False‑Positive**: benign activity triggered rule; detection‑rule needs tuning to reduce noise.
- Hands‑on static lab: triage crypto‑miner alert, inspect event fields, classify as true‑positive and obtain flag `THM{000_SIEM_INTRO}`.

## Challenges & Observations
> - Normalization is critical; detection‑rules work against parsed/normalized fields, raw unparsed logs cannot reliably trigger rules.
> - Correlation is SIEM’s biggest value‑add; individual log entries often look harmless until you combine multiple data‑sources.
> - False‑positives are common; tuning detection‑rules is a regular SOC‑analyst chore.
> - Agents/forwarders are most‑popular ingestion method for endpoints; syslog common for network‑hardware devices like firewalls.
> - This room uses browser‑static simulation lab; **no VM needed**.

## Useful Notes
> Introduction to SIEM Cheat‑Sheet

| Term | Explanation |
|---|---|
| SIEM | Security Information and Event Management |
| Host‑centric logs | Events originating inside a host (registry, process logins) |
| Network‑centric logs | Events generated during network‑level communication (VPN, firewall, web‑traffic) |
| Parsing | Split raw‑log into discrete named fields |
| Normalization | Standardise log‑fields across many different log‑sources |
| Correlation | Link multiple log‑events together across sources to uncover threat‑patterns |
| True‑Positive | Alert matches real malicious activity |
| False‑Positive | Alert fires on harmless activity → requires rule tuning |

**Key Windows Event‑IDs for SIEM rules**
- `104`: Windows event‑log cleared
- `4688`: New process created / program executed

**Ingestion techniques**
1. Agent / Forwarder
2. Syslog
3. Manual Upload
4. Port‑Forwarding

> Lab flag: `THM{000_SIEM_INTRO}`
> Lab note: Task 6 static simulation via `View Site`, no VM deployed.

## Personal Takeaways
> This room teaches the core concepts behind what a SIEM actually solves, not just clicking‑around‑a‑GUI. Normalization and correlation are the superpowers of SIEM, without them you are just looking at piles of disjoint raw log‑text. Alert triage is SOC‑analyst day‑to‑day work: distinguishing true‑positives from false‑positives and knowing when to tune rules. The static simulation gives a quick taste of real‑world alert investigation workflow.
