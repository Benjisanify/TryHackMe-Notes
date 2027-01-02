# TryHackMe: Summit
> Room URL: https://tryhackme.com/room/summit
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / Pyramid‑of‑Pain‑Hands‑On / Purple‑Team‑Simulation / SAL1 Prep

## Room Goal
Hands‑on practical challenge for the **Pyramid of Pain** framework. Iterative purple‑team simulation: defend against an adaptive simulated threat actor named Sphinx. You start blocking trivial indicators (file hashes). Every time you block one indicator, the adversary modifies their tools/infrastructure and moves up the pyramid. Progress from hashes → IPs → domains → host‑/network‑artifacts → tools → finally TTP‑behaviour‑based detection with Sigma rules. The objective is raising the adversary’s operational cost until they abandon the target. Uses a web‑based PicoSecure lab portal (VM/web app lab; premium‑only room). No local evtx files.

## Prerequisites
- Completed **Pyramid of Pain** room (core model understanding)
- Basic familiarity with Sigma detection rules
- Understand how adversaries can trivially change file‑hashes, IP‑addresses and domains
- Deploy lab machine, open the provided PicoSecure web‑portal URL in browser.

**PicoSecure Portal Toolset:**
- `Mail`: Receive status emails from adversary Sphinx after each defensive action
- `Malware Sandbox`: Submit malware samples for dynamic analysis, extract IOCs and behavioural telemetry
- `Manage Hashes`: Hash block‑list management
- `Firewall Manager`: Create egress/ingress IP filter rules
- `DNS Filter`: Block malicious domain‑names
- `Sigma Rule Builder`: Write detection rules for host‑ and network‑behaviour

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Challenge
- Room overview: Purple‑team exercise at PicoSecure. External tester (Sphinx) runs malware samples against your simulated environment. Every defensive counter‑measure triggers the adversary to adapt their attack. Your job is to climb the Pyramid of Pain by applying progressively higher‑order detections, increasing attacker cost until they give up.
- Lab startup steps:
  1. Click **Start Machine**, wait for lab web‑URL to populate.
  2. Open PicoSecure web portal in browser. Familiarise yourself with left‑hand hamburger menu and all six tool modules.
  3. Check Mail inbox for opening introductory message from Sphinx.
- Core simulation flow overview:
    1. Receive malware sample
    2. Submit sample to **Malware Sandbox** for analysis
    3. Extract IOC / behavioural indicator from sandbox report
    4. Apply defensive block/detection rule using matching PicoSecure tool
    5. Check Mail for adversary response email + flag
    6. Adversary modifies their tooling; new malware sample arrives → repeat, move one tier higher on Pyramid of Pain.

#### Simulation step‑by‑step progression through Pyramid‑of‑Pain tiers
1. **Tier 1: Hash Values (Trivial)**
    - Analyse `sample1.exe` in Malware Sandbox, get SHA256 file hash.
    - Navigate to **Manage Hashes**, add hash to block‑list. Save rule.
    - Check Mail: adversary email confirms they modified the binary (single‑bit change defeats hash block). Retrieve first flag.

2. **Tier 2: IP Addresses (Easy)**
    - New sample `sample2.exe`. Sandbox analysis reveals outbound C2 IP address.
    - Open **Firewall Manager**, create egress deny rule for the destination IP.
    - Mail inbox: adversary states they will switch to new IP infrastructure. Collect second flag.

3. **Tier 3: Domain Names (Simple)**
    - Analyse `sample3.exe`. Sandbox network/DNS tab shows malicious C2 domain.
    - Go to **DNS Filter**, create deny rule for the malicious domain.
    - Mail: adversary registers new domain; third flag obtained.

4. **Tier 4: Host & Network Artifacts (Annoying)**
    - Next malware sample. Sandbox reveals unique network‑beaconing pattern / custom User‑Agent artifact.
    - Build basic detection logic for this observable. Adversary must rework malware network code.
    - Retrieve fourth flag from email.

5. **Tier 5: Tools (Challenging)**
    - Adversary changes IP, domains, file‑hashes, but keeps core malware‑tool behaviour.
    - Use sandbox telemetry to identify tool‑specific behaviour pattern.
    - Move to Sigma Rule Builder to create behavioural detection rule for the tool activity.
    - Mail confirms adversary needs to re‑build their tool; get fifth flag.

6. **Tier 6: TTPs (Tough / Apex)**
    - Final phase: adversary changes all IOCs, but retains their core operational TTPs (beaconing‑style C2 callback behaviour).
    - In **Sigma Rule Builder**, write a Sigma rule detecting the *behaviour pattern* (Sysmon network‑connection beaconing), not hard‑coded IOC values. Rule matches the action regardless of IP, domain or malware hash.
    - Validate rule against sample activity. Check Mail for final adversary surrender message and the last challenge flag.
> Note: Every time you apply a successful rule, read the adversary email to understand *why* your current defence can be bypassed (if you are still on lower pyramid tiers).

- After completing all simulation steps submit all flags on TryHackMe task page; mark task finished.

### Task 2 — Conclusion (implicit after simulation)
- Recap key lesson from practical exercise:
    - Blocking low‑level indicators (hashes, IPs, domains) only stops *current sample/infrastructure*. Adversary can cheaply swap these out.
    - Defences targeting **host‑/network‑artifacts, tool‑behaviour and especially TTPs** drastically raise adversary cost, forcing them to re‑engineer malware or abandon target entirely.
    - Real‑world SOC takeaway: Do not over‑rely on static IOC block‑lists; prioritise behaviour‑based detection (Sigma / EDR rules aligned to MITRE ATT&CK TTPs).

## What I Learned
- Hands‑on demonstration of Pyramid of Pain principles: each tier corresponds to how much work an attacker must perform to evade your defences.
- Hash, IP and domain blocks are fast but brittle; trivial for adversary to bypass with small changes.
- Moving up the pyramid to artifacts, tool‑behaviour and TTP‑based detection increases adversary operational overhead significantly.
- Sigma rules enable behaviour‑focused detection, decoupled from static IOC values.
- Purple‑team value: simulating an adaptive adversary shows gaps in your detection strategy. Static IOC lists are not sufficient for robust defence.

## Useful Notes
Lab is web‑based PicoSecure portal; no VM SSH/RDP access.

**Pyramid of Pain order seen in‑simulation:**
1. Hash Values (Trivial) → Manage Hashes
2. IP Addresses (Easy) → Firewall Manager
3. Domain Names (Simple) → DNS Filter
4. Host‑ / Network‑Artifacts (Annoying)
5. Tools (Challenging) → Sigma Rule Builder
6. TTPs (Tough) → Sigma behavioural‑beaconing rule
