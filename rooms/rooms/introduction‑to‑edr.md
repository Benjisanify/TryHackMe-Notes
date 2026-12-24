# TryHackMe: Introduction to EDR
> Room URL: https://tryhackme.com/room/introductiontoedrs
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / EDR‑Endpoint‑Security / SAL1 Prep

## Room Goal
Learn Endpoint Detection & Response (EDR) fundamentals for SOC analysts. Compare EDR against traditional Antivirus, understand EDR architecture (agent/sensor + central console), examine endpoint telemetry data, review detection & response capabilities, and perform hands‑on alert triage inside a simulated EDR web console. No VM required; lab uses browser‑based static EDR dashboard simulation.

## Prerequisites
- Basic knowledge of Windows / Linux / macOS endpoints and common endpoint‑focused attacks
- Understanding of SOC analyst roles and alert triage workflow
- Use embedded **EDR Dashboard** via the “View Site” button in Task 7.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: EDR is a critical SOC security tool for monitoring, detecting and responding to advanced threats running locally on endpoints (workstations, laptops, servers).
- Learning Objectives:
  - Understand EDR basics and core operating principles
  - Differentiate EDR vs traditional Antivirus (AV)
  - Break down EDR solution architecture
  - Identify what telemetry data EDR collects from hosts
  - Review EDR detection techniques and built‑in response actions
  - Triage real‑world‑style alerts within simulated EDR console
- Confirm readiness and mark task finished.

### Task 2 — What is an EDR?
- EDR provides deep endpoint protection for managed devices, even when endpoints are working remotely outside corporate network perimeter.
- Common commercial EDR products: CrowdStrike Falcon, Symantec EDR, SentinelOne EDR, Microsoft Defender for Endpoint.
- **Three core pillars of EDR:**
  1. **Visibility**: Collects granular endpoint activity data (process, registry, file‑system, user actions). Renders process trees, full activity timelines and retains historical endpoint data for threat‑hunting. Provides full context for each detection alert.
  2. **Detection**: Combines signature‑based, behaviour‑based, anomaly and ML‑powered detection; can catch fileless in‑memory malware; supports custom IOC imports.
  3. **Response**: Analyst can perform containment and remediation actions remotely from central console.

> Important note: EDR is an endpoint‑host‑only solution; it **does not natively detect pure network‑level threats**.
- Work through sample process‑tree examples within room material; answer observation‑based questions and mark task complete.

### Task 3 — Beyond the Antivirus
- Core concept: Traditional AV works mostly via static signature matching, like passport checks at an airport. AV can miss new or evasive threats.
- EDR is like internal security officers; continuously monitors *behaviour* after code lands on the host, even if the file has no known malicious signature.
- Walk through a full phishing‑macro attack chain scenario comparing AV vs EDR behaviour step‑by‑step:
    1. User receives phishing Word document with malicious macro
    2. User opens document
    3. Macro executes and spawns PowerShell
    4. Obfuscated PowerShell downloads second‑stage payload
    5. Payload injects into legitimate `svchost.exe`
    6. Attacker obtains remote access

| Attack Step | AV Behaviour | EDR Behaviour |
|---|---|---|
| Download macro document | No action (no known signature) | Logs and monitors file download |
| Open Word document | No action (`winword.exe` is trusted) | Records `winword.exe` execution, continues monitoring |
| Macro spawns PowerShell | No action (macro unknown signature) | Flags unusual parent‑child process relationship |
| Obfuscated PowerShell runs | Usually undetected | Flags obfuscated script activity |
| Injection into svchost.exe | No visibility into memory injection | Detects process injection behaviour |
| Outbound C2 from svchost.exe | Lacks visibility | Flags anomalous outbound connection |
| Final outcome | May mark activity clean | Generates full‑context alert; enables remote analyst response |

> Caveat: Modern AV solutions have added some behavioural features, but EDR delivers far richer telemetry and response capabilities.
- Answer scenario‑based questions and mark task done.

### Task 4 — How an EDR works
Two major architectural components:
1. **EDR Agent / Sensor**: Small software deployed locally on every monitored endpoint. Acts as “eyes and ears”; collects real‑time telemetry; can perform limited local detection logic; forwards data to central console.
2. **EDR Central Console**: Receives streams of telemetry data from all agents. Correlates events, applies threat‑intelligence feeds, machine‑learning models, generates severity‑tagged alerts for SOC analysts.

**Workflow after detection:**
1. Alert arrives with assigned severity (Critical / High / Medium / Low / Informational).
2. SOC analyst acknowledges, prioritises, opens alert for investigation.
3. Analyst reviews all attached telemetry: processes, command‑lines, network connections, registry edits, file events.
4. Analyst classifies verdict: True Positive or False Positive.
5. If True Positive: analyst executes remote response actions via console.

**EDR within security stack:**
EDR rarely operates standalone. It integrates with other tools (firewall, DLP, email gateway, IAM). Most organisations forward EDR alerts and telemetry into a **SIEM** for unified cross‑tool analyst investigations.
- Answer knowledge‑check questions and mark task finished.

### Task 5 — EDR Telemetry
- **Telemetry**: All raw activity data collected by the EDR agent from an endpoint; the “black‑box” record for investigation and threat‑hunting.

Major categories of collected telemetry:
1. **Process executions / terminations**: Track parent‑child process relationships, spot suspicious spawning patterns.
2. **Network connections**: Source/dest IP, ports; detects C2 callbacks, data exfiltration and lateral‑movement attempts.
3. **Command‑line activity**: Captures CMD and PowerShell command‑line arguments; catches obfuscated malicious scripts missed by AV.
4. **File & folder modifications**: Log file creation, deletion, overwrites; useful for ransomware and payload‑dropping activity.
5. **Registry modifications**: Monitors Windows registry changes (persistence mechanisms, configuration tampering).

> Value: Individual events may look harmless on their own; when stitched together via telemetry you can reconstruct the complete attack timeline and root‑cause.
- Answer knowledge‑check questions and mark task complete.

### Task 6 — Detection And Response Capabilities
#### Detection Techniques used by EDR
1. **Behavioural Detection**: Flags suspicious sequences of actions rather than known malware signatures (example: `winword.exe` spawning PowerShell).
2. **Anomaly Detection**: Learns endpoint baseline normal activity; flags deviations from that baseline (can produce false‑positives).
3. **IOC Matching**: Compares observed artefacts (file hashes, IPs, domains) against threat‑intelligence feeds.
4. **MITRE ATT&CK Mapping**: Alerts are tagged with corresponding MITRE tactic + technique so analysts understand which attack stage is occurring (Persistence, Execution, Command & Control etc).
5. **Machine‑Learning**: Identifies complex multi‑stage and fileless attack chains.

#### Manual Response Actions available in EDR Console
- **Isolate Host**: Cut compromised endpoint off from the network; stops lateral movement spread. Use for confirmed severe compromise.
- **Terminate Process**: Kill a specific malicious running process; less disruptive than full host isolation for business‑critical machines.
- **Quarantine File**: Move suspect file to restricted location preventing execution; analyst can later review/restore/delete it.
- **Remote Access (Real‑Time Response / RTR)**: Open remote shell onto endpoint for custom investigation or remediation commands.
- **Artifact Collection**: Remotely pull evidence: memory dumps, Windows event logs, registry hives, folder contents for forensics.

> Response actions can also be partially automated by creating security‑policy rules within EDR.
- Answer task question and mark task done.

### Task 7 — Investigate an alert on EDR
Hands‑on simulation lab:
1. Click **View Site** / EDR Dashboard link to open static simulated EDR console.
2. Scenario: SOC analyst triages multiple medium‑ and high‑severity detections across multiple workstations (`DESKTOP‑HR01`, `WIN‑ENG‑LAPTOP03`, `DESKTOP‑DEV01`).
3. Read alert details, inspect process trees, file paths, network URLs and threat‑intel labels visible inside simulation.
4. Answer observation‑based questions using data from the simulated alerts (no raw flags stored in notes).
> Note: This exercise focuses purely on investigation visibility; you do not perform acknowledgement or response actions in this lab.
- Submit answers and mark task complete.

### Task 8 — Conclusion
- Recap: EDR provides far richer endpoint visibility than traditional antivirus, via agent‑collected telemetry, multiple detection methodologies and powerful remote response controls.
- EDR feeds into larger SOC security tooling ecosystem, most commonly SIEM platforms.
- Reading‑only conclusion; mark task finished.

## What I Learned
- The three EDR pillars: **Visibility, Detection, Response**. Visibility gives full contextual telemetry for each security alert.
- Traditional AV relies heavily on static signatures and can miss modern evasive threats; EDR analyses behaviour and full attack chains on the host.
- EDR architecture = local agent/sensor collecting telemetry + central console for analysis, alerting and remote response.
- Key telemetry categories: process trees, command‑lines, network connections, file‑writes, registry changes. These allow full attack‑timeline reconstruction.
- Detection approaches: behavioural, anomaly, IOC matching, MITRE ATT&CK mapping, machine‑learning.
- Analyst response options: host isolation, process termination, quarantine files, remote shell access, forensic artifact collection.
- EDR data is frequently ingested into SIEM for cross‑solution SOC investigations.

## Useful Notes
No VM or evtx files required. Lab uses static browser‑simulated EDR dashboard focused on reading telemetry and alert properties.
