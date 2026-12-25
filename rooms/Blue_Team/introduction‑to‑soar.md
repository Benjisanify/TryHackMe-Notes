# TryHackMe: Introduction to SOAR
> Room URL: https://tryhackme.com/room/soar
> Date completed: 2026‑12‑24
> Difficulty: Medium
> Category: Blue Team / SOC‑SOAR‑Orchestration‑Automation / SAL1 Prep

## Room Goal
Understand Security Orchestration, Automation and Response (SOAR). Examine pain‑points of traditional manual‑work SOC environments, learn how SOAR solves these problems, study SOAR playbook structure, and walk through a practical threat‑intelligence workflow simulation. No VM required; uses browser‑based workflow simulation.

## Prerequisites
- Completed SOC fundamentals rooms: Junior Security Analyst Intro, SOC L1 triage/reporting
- Working familiarity with SIEM, EDR, threat‑intelligence concepts
- Task 5 includes embedded web simulation for threat‑intel workflow practice, use **View Site** button.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: SOC teams operate a fragmented stack of disjointed security tools: SIEM, EDR, firewalls, threat‑intelligence platforms plus cross‑team communication with IT, management. Traditional manual workflows create pain points including alert fatigue, repetitive manual work, siloed tools, and slow cross‑team coordination. SOAR is designed to mitigate these SOC challenges.
- Learning Objectives:
  - Identify pain‑points within traditional manual‑process SOC
  - Understand how SOAR capabilities resolve those pain‑points
  - Learn SOAR playbook concepts and building‑blocks
  - Complete hands‑on threat‑intelligence workflow simulation
- Read introduction content and mark task finished.

### Task 2 — Traditional SOC and Challenges
Core problems faced by SOC without SOAR automation:
1. **Tool Silos**: Security tools (SIEM, EDR, firewall, TI platform) operate independently. Analysts must manually jump between many separate consoles to gather evidence and perform actions.
2. **Repetitive Manual Tasks**: Many alert‑response steps are identical for recurring alerts (e.g. investigating known‑bad IOCs). Analysts repeat these steps manually, wasting shift‑time.
3. **Alert Fatigue**: High volume of incoming alerts burns down analyst capacity; real threats risk being overlooked.
4. **Inconsistent Response**: Different analysts may follow different investigative steps for identical alert types; response quality varies between individuals.
5. **Slow Cross‑Team Communication**: Manual emails / chat messages to IT / asset‑owners introduce delays during incidents.
6. **Difficult Reporting**: Manually compile metrics, incident timelines and reports from multiple tool outputs.

> Without SOAR, every tool query, containment action and notification is performed by a human analyst across separate interfaces.
- Answer knowledge‑check questions, mark task done.

### Task 3 — Overcoming SOC Challenges with SOAR
**SOAR = Security Orchestration, Automation and Response**
Three core pillars of SOAR:
1. **Orchestration**: Connect / integrate all disjointed security tools (SIEM, EDR, firewall, threat‑intel, ITSM) into one central platform. API‑driven connections allow SOAR to send commands and pull data from each tool without the analyst manually opening each console.
2. **Automation**: Automate repetitive, well‑defined tasks that analysts would otherwise execute manually. Example: automatically lookup an IOC against threat‑intel feeds when an alert fires.
3. **Response**: Execute full end‑to‑end incident‑response workflows, combining automated steps plus human‑approval gates for high‑risk actions.

How SOAR addresses traditional SOC pain‑points:

| SOC Challenge | SOAR Mitigation |
|---|---|
| Tool silos | Orchestration integrates all security tools via APIs inside single SOAR UI |
| Repetitive manual work | Automate repeatable investigation / enrichment tasks |
| Alert fatigue | Auto‑triage low‑risk known‑benign alerts, reduce analyst load |
| Inconsistent response | Standardised playbooks enforce identical investigation steps for same alert type |
| Slow cross‑team communication | Automate notifications / ticket creation for IT / stakeholders |
| Hard manual reporting | Auto‑collect evidence, timelines and generate incident reports |

Common commercial SOAR products: Splunk SOAR, Palo Alto Cortex SOAR, IBM Resilient.
- Complete task questions and mark task complete.

### Task 4 — Building SOAR Playbooks
**Playbook**: Reusable, ordered workflow in SOAR that defines step‑by‑step actions to run for a specific alert or incident scenario (e.g. “Phishing Email Alert Playbook”). Playbooks combine automated actions, condition‑based branching logic, and human approval prompts.

Playbook building‑block components:
1. **Trigger**: Event that starts playbook execution. Examples: new SIEM alert, new EDR detection, manual analyst launch.
2. **Automated Actions**: API calls to integrated tools: IOC lookup, query EDR for host data, create ITSM ticket, send chat notification.
3. **Conditions / Branches**: `If‑Then‑Else` logic; workflow follows different paths depending on returned data. Example: *If IP is known malicious → run block‑IP action; Else stop playbook*.
4. **Human Approval Gates**: Pause automated workflow, prompt analyst for manual decision before high‑risk actions (e.g. host isolation). Prevents un‑supervised destructive automated actions.
5. **Output / Reporting**: Save collected evidence, generate notes / incident summary for case file.

> Important note: SOAR playbooks do **not** replace human analysts. They remove repetitive busy‑work; complex judgement still requires L1/L2 analyst input via approval gates.
- Answer knowledge‑check questions on playbook components; mark task finished.

### Task 5 — Threat Intel Workflow Practical
Browser‑based SOAR playbook simulation lab:
1. Click **View Site** button to open simulated SOAR workflow environment.
2. Scenario: Playbook triggered by a new SIEM alert containing a suspicious IP indicator. Walk through full threat‑intelligence enrichment playbook sequence:
    1. Playbook trigger fires from incoming SIEM alert
    2. Automated step: Extract suspicious IP IOC from alert payload
    3. Automated step: Query threat‑intelligence feed to check if IP is known malicious
    4. Condition‑branch:
        - If IP = Malicious → proceed to human‑approval gate for firewall‑block action
        - If IP = Benign → close playbook and tag alert as false‑positive
    5. Human‑approval prompt: Analyst reviews collected evidence and approves / denies block‑IP action
    6. Post‑action steps: Write results back to SIEM, create ITSM case‑ticket, notify SOC team chat channel
3. Follow simulation steps, answer observation‑based questions; collect simulation flag (flag value not stored in notes).
> Reset simulation UI if workflow gets stuck.
- Mark task complete.

### Task 6 — Conclusion
- Recap: SOAR solves SOC tool‑silo and manual‑work problems via orchestration, automation, response playbooks. Playbooks blend automatic steps with human‑decision gates for high‑risk operations.
- Preview follow‑on SOC‑path learning material; reading‑only task, mark finished.

## What I Learned
- Traditional SOC pain‑points: tool silos, repetitive manual steps, alert fatigue, inconsistent response, slow communications, hard manual reporting.
- SOAR three pillars: **Orchestration (tool integration via APIs), Automation (repeat‑task scripting), Response (end‑to‑end incident workflows)**.
- Playbooks are reusable SOAR workflows built from trigger, automated actions, conditional branches, human approval gates, reporting outputs.
- Human approval gates are critical for dangerous containment actions (host isolation, IP blocking) to prevent unsafe fully‑autonomous response.
- SOAR augments analysts; it does **not** replace analyst critical‑thinking and judgement.

## Useful Notes
No VM or evtx log analysis. Lab is browser‑based SOAR workflow simulation.

**SOAR Quick Reference**
- Orchestration: Connect disparate security tools together
- Automation: Run repetitive tasks without manual clicking
- Response: End‑to‑end incident‑handling workflows via playbooks
- Playbook components: Trigger → Actions → Conditions → Human Gates → Reporting
