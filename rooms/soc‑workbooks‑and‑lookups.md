# TryHackMe: SOC Workbooks and Lookups
> Room URL: https://tryhackme.com/room/socworkbookslookups
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Triage‑Workbooks / Context‑Lookups / SAL1 Prep

## Room Goal
Learn how internal corporate reference resources improve L1 alert triage efficiency. Understand asset inventories, identity inventories, network diagrams, and SOC workbooks (runbooks). Learn about **enrichment** — gathering external/internal context for alerts, and practice the full workflow inside the embedded browser‑based SOC simulation dashboard. No VM required.

## Prerequisites
- Completed previous SOC‑L1 rooms: *SOC L1 Alert Triage* and *SOC L1 Alert Reporting*
- Basic understanding of alert triage, five‑ws reporting, escalation procedures
- Use embedded web‑based SOC dashboard simulation; reset if lab state breaks.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: L1 analysts do not triage alerts using only SIEM logs. Organisations maintain reference resources to add business context to security alerts. Without this context it is hard to tell normal business activity from malicious activity.
- Learning Objectives:
  - Use asset‑inventory and identity‑inventory for alert context
  - Read and interpret enterprise network diagrams
  - Understand SOC workbook (runbook) structure and purpose
  - Practice end‑to‑end alert investigation with lookups and workbook guidance in simulation
  - Reinforce knowledge for SOC Simulator and SAL1 certification
- Confirm access to the SOC dashboard simulation and mark task finished.

### Task 2 — Assets & Identities
Two core lookup databases every SOC analyst uses during triage:
1. **Identity Inventory**: Directory of employees; includes username, email, job‑role, department, access permissions. Source example: HR platforms such as BambooHR.
2. **Asset Inventory**: Record of organisation hardware and servers; includes hostname, IP‑address, location, business purpose, data stored on that asset, assigned owner.

**Lab workflow steps:**
1. Inside SOC dashboard simulation open identity‑inventory table, lookup user entries to confirm employee roles.
2. Open asset‑inventory table to check server purpose and stored data.
3. Analyse provided scenario; cross‑reference alert details against inventory records to judge whether observed activity is legitimate business behaviour.
4. Answer observation‑based questions and mark task complete.

> Key takeaway: If an alert references a file‑server, check asset inventory to know *what data lives there* before you decide true‑positive / false‑positive verdict.

### Task 3 — Network Diagrams
- Network diagrams show organisation network layout: subnets, servers, firewalls, exposed services, port mappings, VPN access boundaries.
- Critical lookup use‑cases for L1:
  - Confirm which services are supposed to be exposed externally
  - Map an observed IP‑address back to its corresponding subnet and asset group
  - Understand normal traffic flows across zones to spot anomalous cross‑subnet movement

**Lab workflow steps:**
1. Review the provided corporate network diagram inside simulation.
2. Identify which service listens on given public port; map given IP‑address to its subnet.
3. Analyse alert scenario combining VPN brute‑force + database subnet scanning; use diagram context to classify alert verdict (True Positive).
4. Answer task questions and mark task done.

### Task 4 — Workbooks Theory
**SOC Workbook (Runbook)**: Standardised step‑by‑step investigation guide for a specific alert‑type (example: “Unusual Login Location” workbook). Designed for L1 analysts to follow repeatable investigation steps.

Typical workbook phases:
1. **Alert Context**: Summary of what this alert signals, common real‑world threat scenarios.
2. **Lookup / Enrichment phase**: Gather context from identity inventory, asset inventory, network diagrams, threat‑intelligence feeds.
    > **Enrichment**: Process of adding contextual information about users, hosts, or IP addresses to raw alert data.
3. **Investigation steps**: Specific checks to perform within SIEM / EDR logs.
4. **Verdict guidance**: Conditions for classifying True‑Positive or False‑Positive.
5. **Reporting & Escalation guidance**: What evidence to document, when to escalate to L2.

- Review example workbook for “Unusual Login Location” alert; examine enrichment‑phase sources (BambooHR as identity inventory source).
- Complete knowledge‑check questions and mark task finished.

### Task 5 — Workbooks Practice
Interactive hands‑on simulation lab:
1. Open SOC dashboard simulation. Select assigned alert case.
2. Load the matching SOC workbook for this alert type and strictly follow every step in order:
    1. Perform enrichment lookups: cross‑check identity inventory, asset inventory, network diagram.
    2. Investigate related logs within SIEM.
    3. Apply workbook verdict‑decision criteria to reach True‑Positive or False‑Positive conclusion.
    4. Write structured analyst comment using Five‑Ws format.
    5. Follow workbook instructions whether to close alert or escalate to L2 analyst.
3. Complete all steps correctly to receive simulation challenge flag (no raw flag stored in notes).
4. Answer task questions and mark task complete.

> Note: If simulation fails to award flag, reset dashboard and redo workbook steps in exact sequence.

### Task 6 — Conclusion
- Recap: Asset inventory, identity inventory and network diagrams are critical lookup resources; workbooks give repeatable investigation playbooks for L1 analysts. Enrichment adds business context so you avoid mis‑classifying legitimate corporate activity as malicious.
- Preview next rooms in SOC‑team‑internals learning path. Reading‑only, mark task finished.

## What I Learned
- Raw SIEM alert logs alone often lack business context. You need external lookup resources for accurate triage.
- **Identity inventory**: tells you who a user is, their job‑role and expected access.
- **Asset inventory**: tells you what data and business purpose an affected host serves.
- **Network diagrams**: help map IPs to subnets and validate expected exposed services and traffic flows.
- **Workbooks / Runbooks** define repeatable investigation steps for common alert types. **Enrichment** is the step where you pull context from those reference resources.
- Workbooks also tell you what to document and when to escalate; they reduce guess‑work for Tier‑1 analysts.
- Mis‑triage risk increases heavily if you skip enrichment lookups; legitimate business activity can look suspicious in raw logs.


## Useful Notes
No VM, evtx or command‑line tools. All lab work is browser‑simulated SOC dashboard focused on lookup resources and workbook‑driven triage.
