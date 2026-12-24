# TryHackMe: SOC L1 Alert Triage
> Room URL: https://tryhackme.com/room/socl1alerttriage
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Alert‑Triage / SAL1 Prep

## Room Goal
Master the end‑to‑end L1 SOC analyst alert workflow: understand how raw events turn into security alerts, learn alert metadata/properties, apply alert prioritisation rules, and perform hands‑on triage inside the embedded TryHackMe simulated SIEM dashboard. This room prepares you for the SOC Simulator and SAL1 certification. No VM required; all practical work uses the browser‑based SOC dashboard simulation.

## Prerequisites
- Basic understanding of common Windows / Linux & network attacks
- Knowledge of SOC team roles and Tier‑1 analyst responsibilities
- Access embedded **SOC Dashboard** via the room’s “Open” button; you can reset the dashboard using the **Restart** button in the top‑right if your lab state breaks.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Alerts are the core work item for SOC teams; incorrect triage can result in missed breaches.
- Review learning objectives:
  - Understand what a SOC alert is
  - Learn alert fields, statuses, and verdict classification
  - Follow standard L1 alert triage workflow
  - Hands‑on practice inside simulated SIEM dashboard
  - Build foundational knowledge for SAL1 certification & SOC Simulator
- Launch the embedded SOC dashboard simulation; confirm readiness and mark task finished.

### Task 2 — Events and Alerts
- Understand the pipeline:
  `Event occurs → OS/device logs event → logs forwarded to SIEM/EDR → detection rule matches → alert fires`
- SOC teams ingest millions of raw logs every day; alerts filter noise so analysts only review suspicious activity instead of all raw logs.
- Review alert‑management platform types:

| Solution | Examples | Description |
|---|---|---|
| SIEM System | Splunk ES, Elastic | Primary platform for most SOC alert handling |
| EDR / NDR | MS Defender, CrowdStrike | Endpoint/network detection tools; alerts normally fed into SIEM |
| SOAR System | Splunk SOAR, Cortex SOAR | Aggregates alerts from multiple security products for large SOCs |
| ITSM System | Jira, TheHive | Ticket / case management for security events |

- Review team roles and responsibilities for alert handling:
  - **L1 Analyst**: First reviewer; triage alerts, separate true‑positive threats from false‑positive noise; escalate real threats to L2.
  - **L2 Analyst**: Receives escalated alerts, conducts deeper investigation and remediation.
  - **SOC Engineer**: Build detection rules, ensure alerts contain sufficient data for triage.
  - **SOC Manager**: Tracks triage quality, response‑time KPIs.
- Explore the SOC dashboard UI; answer observation‑based questions and mark task done.

### Task 3 — Alert Properties
Study the standard metadata properties that every alert contains across SIEM platforms:

| # | Property | Description | Examples |
|---|---|---|---|
| 1 | Alert Time | When the alert triggered (can lag behind the actual event time) | Alert Time: Mar‑21 15:35; Event Time: Mar‑21 15:32 |
| 2 | Alert Name | Rule‑generated summary of suspicious activity | Unusual Login Location, Windows RDP Bruteforce |
| 3 | Alert Severity | Urgency level set by detection engineers; can be adjusted by analysts | Low, Medium, High, Critical |
| 4 | Alert Status | Workflow state of the alert ticket | New / Unassigned, In Progress, Closed / Resolved |
| 5 | Alert Verdict (Classification) | Analyst’s conclusion: real threat or noise | True Positive, False Positive |
| 6 | Alert Assignee | Analyst responsible for working the alert | Individual analyst username |
| 7 | Alert Description | Rule logic, why activity is suspicious, triage guidance | Rule explanation, attack context |
| 8 | Alert Fields | Raw trigger data: hostname, command‑line, source‑IP, user accounts | Affected host, source‑IP, executed command |

- Inspect example alerts within the SOC dashboard simulation; answer observation‑based questions and mark task complete.

### Task 4 — Alert Prioritisation
Prioritisation defines which alert an L1 analyst should work first when many alerts sit in the queue. Standard workflow steps:
1. **Filter**: Select only new / unassigned alerts; do not touch alerts already owned by other analysts.
2. **Sort by severity**: Process in order `Critical → High → Medium → Low`.
3. **Sort by time (same severity)**: Work oldest alerts first. Older potential compromises give attackers more time to act within the network.

> Note: Every SOC team may customise their own prioritisation rules within their SIEM tooling.

- Inside SOC dashboard simulation: apply prioritisation rules, assign the highest‑priority alert to yourself, and change its status to **In Progress**.
- Answer task questions and mark task finished.

### Task 5 — Alert Triage
Full three‑phase triage workflow for L1 analysts:

#### 1. Initial Actions
1. Assign alert to yourself
2. Set status to `In Progress`
3. Read alert name, description and key alert‑fields to build context before investigation.

#### 2. Investigation
Use workbooks / runbooks (standardised investigation guides) if available. Key investigation steps:
1. Identify affected assets: users, hostnames, network resources.
2. Understand what suspicious action triggered the alert.
3. Review surrounding events (logs just before and after the alert event for activity correlation).
4. Cross‑reference with threat‑intelligence sources for context.

#### 3. Final Actions
1. Reach verdict: **True Positive (malicious activity)** or **False Positive (benign / rule misfire)**.
2. Write detailed comment documenting your investigation steps and reasoning for your verdict.
3. Update alert status to `Closed`.
> Reminder: If lab produces no flag after triage, click dashboard **Restart** button to reset simulation state and retry.

- Complete triage for three prioritised alerts within the SOC dashboard simulation; collect simulation flags (not stored in these notes). Answer task questions and mark task done.

### Task 6 — Conclusion
- Recap: Triage is only the starting point. True‑positive alerts will require escalation, formal reporting, and remediation work handled in follow‑on SOC‑training rooms.
- Confirm readiness for next SOC‑learning modules and mark task finished.

## What I Learned
- Events are raw log entries; alerts are notifications created when detection rules match suspicious patterns within logs.
- Important distinction: **Severity = how bad it would be if true; Status = workflow state; Verdict = analyst’s final conclusion**.
- Standard prioritisation: filter unassigned alerts → sort severity high‑to‑low → oldest first for equal severity.
- L1 triage phases: Initial ownership → technical investigation → final verdict + documentation.
- Workbooks / runbooks give analysts repeatable playbooks for investigating common alert types.
- Even within simulation, documentation and comments are mandatory; closing an alert without justification is incomplete work.

3. Suggested commit message: `Add notes for SOC L1 Alert Triage + update README progress tracker`

Share the next TryHackMe room URL when you are ready to continue building your repo documentation.
