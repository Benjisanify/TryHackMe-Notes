# TryHackMe SOC‑Sim: Phishing Unfolding (v2)
> Scenario URL: https://tryhackme.com/soc‑sim/scenarios?scenario=phishing‑unfolding‑v2
> Date completed: 2026‑12‑24
> Difficulty: Medium
> Category: Blue Team / SOC‑Simulator / Incident‑Response / Phishing‑Breach‑Simulation / SAL1 Prep

## Scenario Goal
Live real‑time SOC‑Simulator exercise: A spear‑phishing attack unfolds dynamically inside the TryHatMe corporate environment. Alerts stream in as the breach progresses: initial email delivery → user execution → PowerShell activity → reverse‑shell callbacks → DNS beaconing. Your job as Tier‑1 SOC analyst: triage incoming alerts, distinguish true‑positive / false‑positive, correlate cross‑tool logs (SIEM + EDR), document attack‑chain events and write proper Five‑Ws case reports to close each true‑positive alert. **No static VM; runs fully inside the browser‑based SOC‑Sim web interface.**

## Prerequisites
- Completed full Phishing Analysis module (Fundamentals / In Action / Tools / Prevention / Greenholt Phish / Snapped Phish‑ing Line)
- Understand SOC alert triage, Five‑Ws report writing, MITRE ATT&CK mapping for phishing and post‑exploitation behaviours
- Know how to assign alerts, investigate raw logs, draft and submit case‑reports inside TryHackMe SOC‑Sim UI.

## Scenario Workflow (step‑by‑step SOC‑Sim procedure)

### Step 1 — Launch Scenario
1. Open the scenario link inside browser, click **Start Scenario**.
2. You land on main SOC‑Sim dashboard: overview stats, alert queue navigation pane, access to embedded SIEM/EDR log viewer, case‑report editor.
3. Alerts will arrive incrementally in real‑time as the simulated attacker progresses through breach stages.
> Important: Do not rush triage; you must wait for new alerts to populate as attack unfolds.

### Step 2 — Initial spear‑phishing alert (Initial Access / T1566.001 Spear‑phishing Attachment)
1. First alert arrives: `Suspicious inbound spear‑phishing email`.
2. Assign alert to yourself. Open investigation view:
    - Inspect email metadata: spoofed sender, malicious attachment.
    - Review mail‑gateway logs; confirm multiple employees received this message.
3. Verdict: **True Positive**.
4. Write case report (Five‑Ws format):
    - Who: External threat‑actor, multiple internal recipients.
    - What: Spear‑phishing email with malicious attachment delivered to corporate mailboxes.
    - When: Timestamp from alert/logs.
    - Where: Corporate email environment.
    - Why: Initial access vector for adversary breach.
    - Map to MITRE ATT&CK: `T1566.001 Spear‑phishing Attachment`.
    - Recommended actions: Warn recipients, block sending infrastructure, monitor hosts for attachment‑execution events.
5. Submit report and close alert.

### Step 3 — User executes malicious attachment (User Execution / T1204.002 Malicious File)
1. Next alert streams in: `Suspicious file execution on endpoint`.
2. Investigate in EDR log viewer:
    - Identify affected workstation hostname and end‑user account.
    - Confirm the user opened the attachment from the earlier phishing email.
    - Observe spawned child‑process activity (PowerShell spawning).
3. Verdict: **True Positive**.
4. Complete case report, map to `T1204.002 Malicious File`. Note that adversary now has initial code‑execution inside corporate network.
5. Submit report, close alert.

### Step 4 — Malicious PowerShell execution (Execution / T1059.001 PowerShell)
1. New alert: `Suspicious PowerShell activity detected`.
2. Inspect EDR process‑tree and command‑line logs:
    - Observe obfuscated / encoded PowerShell arguments originating from the attachment process.
    - Confirm this is not legitimate admin‑activity for this end‑user.
3. Verdict: **True Positive**.
4. Report: document obfuscated command‑line string, map MITRE `T1059.001 PowerShell`. Flag that adversary is running post‑exploitation code.
5. Submit report.

### Step 5 — Reverse‑shell & outbound C2 beaconing (Command and Control / T1059.001 + T1071.001 Application Layer Protocol: Web Protocols)
1. Follow‑on alerts appear: `Unusual outbound reverse‑shell connection` + `Suspicious periodic DNS beaconing`.
2. Correlate across SIEM network logs + EDR telemetry:
    - Same compromised host from prior alerts is making repeated outbound connections to unknown external adversary‑controlled IP / domain.
    - Periodic beacon callbacks confirm active C2 channel.
3. Verdict: **True Positive**.
4. Case‑report: note C2 destination IOCs (defang URLs/domains), map to ATT&CK C2 tactics. Recommend host isolation as containment action.
5. Submit report.

### Step 6 — Additional noise / false‑positive alerts
Some alerts that spawn during scenario are benign false‑positives:
- Legitimate scheduled user PowerShell scripts.
- Normal office web‑browsing traffic.
> For each FP alert: assign, investigate, mark verdict False‑Positive, write short report explaining why activity is expected business‑behaviour, close alert.

### Step 7 — Finish Scenario
- You must triage **all generated alerts** (both TP and FP), submit valid case‑reports for every alert in queue.
- When every alert is closed the scenario completes; you receive final score / performance summary (MTTA, accuracy, XP reward).
> If scenario incomplete: revisit alert‑queue; you may have unassigned / unclosed alerts waiting.

## What I Learned
- Real‑world SOC incident handling: breaches unfold sequentially; alerts arrive over time, not all at once.
- Correlate multiple alerts together: phish email → file execution → powershell → C2 beaconing forms full end‑to‑end attack‑chain.
- Distinguish true‑positive breach indicators from background benign noise false‑positives inside same alert‑queue.
- SOC‑Sim workflow fundamentals: assign alert → investigate cross‑source logs → determine verdict → document Five‑Ws case‑report with MITRE ATT&CK mapping → close alert.
- Properly document containment recommendations inside your report (warn users, block IOCs, isolate compromised host).

## Challenges & Observations
> - Patience required; you cannot force new alerts, you have to wait for simulated attack progression.
> - Must correlate multiple separate alerts together to reconstruct full attack chain; single alert only shows one small fragment of breach.
> - Forgetting to map MITRE ATT&CK techniques inside case‑report can lower scenario score.

## Useful Notes
> SOC‑Sim UI key actions
> 1. Assign alert: click user‑icon button next to alert entry.
> 2. Investigate: open alert details → view SIEM / EDR raw logs.
> 3. Write case‑report: select verdict TP / FP; fill Five‑Ws + MITRE mapping + recommended response actions.
> 4. Submit report to close alert.

## Personal Takeaways
> This is high‑fidelity simulation of a real‑world phishing‑driven breach.
> As Tier‑1 analyst you don’t get the full attack story upfront; you assemble the picture piece‑by‑piece as each alert arrives, and each alert requires proper documented reporting before closure.
