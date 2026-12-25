# TryHackMe: Introduction to SIEM
> Room URL: https://tryhackme.com/room/introtosiem
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑SIEM‑Fundamentals / SAL1 Prep

## Room Goal
Learn Security Information and Event Management (SIEM) core concepts for SOC analysts. Understand different log source categories, problems with scattered raw logs, SIEM key capabilities (collection, parsing, normalization, correlation, alerting, dashboards). Study log ingestion methods, detection‑rule logic, and complete a browser‑based static SIEM dashboard simulation lab. No VM required.

## Prerequisites
- Basic understanding of host‑level logging (Windows Event Log, Linux log files)
- Familiarity with SOC analyst alert‑triage workflow
- Task 6 contains embedded SIEM simulation lab, use **View Site** button to open dashboard.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: SIEM is the primary core platform used inside SOC environments. It ingests logs from many disparate devices, normalizes formats, correlates events and generates security alerts.
- Learning Objectives:
  - Classify different log‑source types
  - Understand limitations of working with isolated scattered logs
  - Recognize business‑security value of SIEM
  - Explore core SIEM features
  - Understand log‑source varieties and log‑ingestion mechanisms
  - Learn SIEM alert‑trigger logic and basic alert‑analysis workflow
- Review definition: **SIEM = Security Information and Event Management**.
- Mark task finished.

### Task 2 — Logs Everywhere, Answers Nowhere
Two major categories of log sources across enterprise networks:
1. **Host‑Centric Log Sources**: Events originating *inside an endpoint itself*.
    - Examples: user file‑access, authentication attempts, process execution, Windows registry edits, PowerShell activity.
2. **Network‑Centric Log Sources**: Events generated from traffic moving *across the network*.
    - Examples: SSH connections, FTP file transfers, web‑site traffic, VPN remote‑access activity, firewall traffic logs.

Problems when logs remain scattered across individual devices with no central system:
1. **Massive volume**: Hundreds of events per‑second across many devices. Manual inspection is impractical.
2. **No centralisation**: You must RDP/SSH into each separate machine to collect evidence during incidents.
3. **Limited context**: Single isolated log event often looks harmless; malicious behaviour only becomes visible when you correlate multiple different log‑sources together.
4. **Impossible manual analysis**: Human analysts cannot manually process the full volume of raw logs.
5. **Mixed log formats**: Windows, Linux, firewalls and web‑servers each produce logs in completely different text formats.

- Answer classification questions (registry = host‑centric; VPN = network‑centric), mark task complete.

### Task 3 — Why SIEM?
SIEM solves the above challenges. Core SIEM functional capabilities:
1. **Centralized Log Collection**: Pull logs from endpoints, servers, network‑appliances via agents / APIs into a single repository.
2. **Parsing & Normalization**:
    - **Parsing**: Split raw unstructured log‑text into labelled searchable data‑fields.
    - **Normalization**: Convert logs from many different sources into one consistent unified field format for uniform searching.
3. **Log Correlation**: Link separate events from multiple log‑sources across time to reconstruct full activity chains.
    > Example: VPN login from unfamiliar IP + shared‑drive file access + PowerShell execution + outbound network connection individually look benign; together they indicate potential compromise & data‑exfiltration.
4. **Real‑Time Alerting**: Detection rules evaluate ingested logs; trigger analyst notifications whenever rule‑conditions match.
5. **Dashboards & Reporting**: Visual summaries; examples: failed‑login counts, ingested‑event volume, triggered‑rule statistics, source‑IP charts.

> Additional SIEM features not covered in‑depth: threat‑intelligence feed integration, long‑term data retention, powerful search‑query capabilities.
- Mark task finished.

### Task 4 — Log Sources and Ingestion
Examine sample logs from common devices:
- **Windows**: Logs stored in `.evtx`; viewed in `eventvwr.msc` Event‑Viewer; each activity assigned unique Event‑ID.
- **Linux key log file locations**:
    - `/var/log/httpd` → HTTP web‑server access & error logs
    - `/var/log/cron` → scheduled cron‑job activity
    - `/var/log/auth.log` / `/var/log/secure` → authentication events
    - `/var/log/kern` → kernel‑level system events
- **Web‑server logs (Apache)**: record every client HTTP request: source‑IP, timestamp, request‑path, response‑code, user‑agent string.

Common **Log‑Ingestion Methods** to ship logs into SIEM:
1. **Agent / Forwarder**: Lightweight software installed locally on each endpoint to capture and forward logs (Splunk Universal Forwarder example).
2. **Syslog**: Standard network protocol widely used by network appliances to stream real‑time log data.
3. **Manual Upload**: Import offline saved log files (evtx, raw text logs) for retrospective analysis.
4. **Port‑Forwarding**: SIEM listens on a designated network port; devices push logs directly to that port.

- Answer knowledge‑check question for Linux HTTP log file‑path; mark task done.

### Task 5 — Alerting Process and Analysis
**Detection Rules**: Logical conditional statements that define what activity should trigger a SIEM alert.

Sample rule examples:
- 5 failed login attempts within 10 seconds → alert: *Multiple Failed Login Attempts*
- Failed logins followed immediately by successful login → alert: *Successful Login After Multiple Login Attempts*
- USB‑device insertion event (if USB is organisation‑blocked policy)
- Outbound traffic exceeding 25 MB → alert: *Potential Data‑Exfiltration Attempt*

Two concrete Windows Event‑ID rule examples:
1. **Event ID 104**: Windows Event‑log cleared → rule triggers alert `Event Log Cleared` (attacker anti‑forensics behaviour).
2. **Event ID 4688**: Windows process‑creation event; rule matches when `NewProcessName` field contains `whoami` → alert `WHOAMI command Execution DETECTED`.

> Normalized parsed log‑fields are critical for detection‑rules to work reliably.

**Alert‑Investigation Workflow for SOC Analyst**:
1. Review dashboard, open triggered alert, inspect raw associated log‑events.
2. Evaluate whether activity is real threat or noise:
    - **False Positive**: Benign legitimate activity triggered rule. Requires rule‑tuning to reduce future noise.
    - **True Positive**: Confirmed malicious activity; proceed with response actions.
3. Possible analyst response actions: contact asset‑owner, isolate compromised host, block malicious source‑IP, escalate to incident‑response.

- Answer task questions (Event‑ID 104 for log‑clear events; False‑Positive alerts often need rule‑tuning). Mark task complete.

### Task 6 — Lab Work (SIEM Simulation)
Browser‑based static SIEM dashboard simulation lab workflow:
1. Click **View Site** button to open simulated SIEM lab environment.
2. Press **Start Suspicious Activity** button to generate simulated malicious events and trigger an alert.
3. Inspect the triggered alert and underlying raw log‑event records inside simulation:
    - Identify the suspicious process executable responsible for firing alert
    - Note user‑account that executed the process
    - Record affected host‑name
    - Identify which keyword‑term triggered the SIEM detection rule match
4. Classify the alert verdict: True‑Positive or False‑Positive.
5. Select the correct verdict‑action inside simulation UI to receive lab challenge flag (flag value not stored within these notes).
6. Answer all room task questions and mark task finished.

> Note: This is static simulation, no live SIEM instance. Reset lab view if state breaks.

### Task 7 — Conclusion
- Recap: SIEM solves the operational pain of scattered multi‑source logs via collection, normalization and correlation. Detection rules generate alerts for analyst triage.
- Lists follow‑on TryHackMe rooms for deeper SIEM / Splunk / ELK investigation practice. Reading‑only conclusion, mark task finished.

## What I Learned
- Two primary log‑source groups: host‑centric (endpoint‑internal events) and network‑centric (cross‑network traffic events).
- Raw logs from different devices have incompatible formats; SIEM parsing + normalization makes them searchable under shared fields.
- Correlation is SIEM’s superpower: single events may look harmless; combining multiple log‑sources reveals attack‑chains.
- Multiple log‑ingestion pathways exist: agents, syslog, manual upload, port forwarding.
- Detection rules are conditional logic based on normalized log‑fields (Event‑IDs, process‑names, IP‑addresses etc).
- False‑positive alerts require rule‑tuning; true‑positives require containment / investigation / escalation.
- SIEM dashboards give SOC analysts high‑level at‑a‑glance visibility across whole enterprise environment.

## Useful Notes
No VM or evtx imports; lab is static browser‑simulated SIEM dashboard.

**Relevant Windows Event‑ID Quick Reference**
- 104 → Windows Event‑log cleared
- 4688 → Windows process creation events

3. Suggested commit message: `Add notes for Introduction to SIEM + update README progress tracker`

Send over the next TryHackMe room URL whenever you want to continue building your notes repository.
