# TryHackMe: Eviction
> Room URL: https://tryhackme.com/room/eviction
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / MITRE‑ATT&CK‑Practical / APT‑Analysis / SOC‑Incident‑Simulation / SAL1 Prep

## Room Goal
Practical hands‑on MITRE ATT&CK exercise. You act as SOC analyst **Sunny** at E‑corp. Threat intelligence warns that the real‑world APT28 threat group may target your organisation. Work with an ATT&CK Navigator layer for APT28, map the adversary’s full attack lifecycle (reconnaissance → initial access → execution → persistence → discovery → lateral‑movement → exfiltration), identify relevant techniques, find detection telemetry sources, and simulate evicting the adversary from the network before they steal intellectual property. Premium‑only room; browser‑based ATT&CK Navigator analysis + scenario‑based questions, no VM required.

## Prerequisites
- Completed **MITRE** room, understand ATT&CK Tactics / Techniques / Navigator layers
- Basic APT threat‑intelligence awareness
- You will load a pre‑built APT28 ATT&CK Navigator layer to answer scenario‑driven task questions.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Understand the adversary
- Room scenario: E‑corp manufactures rare‑earth metals. SOC analyst Sunny receives threat intelligence warning of potential APT28 activity targeting similar organisations.
- Objective: Use the provided APT28 ATT&CK Navigator layer to study the group’s known TTPs, identify detection points across the full attack chain, and simulate stopping the adversary before data theft occurs.

**Key APT28 technique observations from Navigator layer:**
1. **Reconnaissance & Initial Access**: `Spearphishing Link (T1598.003)` serves dual‑purpose: used for recon data‑gathering *and* for gaining initial access to victim environments.
2. **Resource Development**: APT28 commonly compromises **email accounts** as part of building attack resources for social‑engineering operations.
3. **User Execution**: Two primary user‑execution vectors: `Malicious File` and `Malicious Link` (spear‑phishing lures).
4. **Execution**: APT28 leverages scripting interpreters **PowerShell** and **Windows Command Shell** to run payloads; also abuses `rundll32.exe` for proxy execution / defense evasion.
5. **Discovery**: Uses **Network Sniffing** (example tool: `tcpdump`) to gather internal network information on compromised hosts.
6. **Lateral Movement**: Exploits **SMB / Windows Admin Shares** to move laterally across internal workstations and servers.
7. **Objective / Exfiltration**: Primary goal is intellectual‑property theft; high‑value target repository is **SharePoint**. May use external / multi‑hop proxies for data exfiltration.

**Lab workflow steps:**
1. Import / open the provided APT28 ATT&CK Navigator layer.
2. Step through each attack phase: Recon → Initial Access → Execution → Persistence → Evasion → Discovery → Lateral Movement → Collection & Exfiltration.
3. Answer scenario‑based questions derived from Navigator layer contents.
4. Identify telemetry sources you would monitor in SIEM / EDR to spot each APT28 technique.
5. Complete all questions to finish the simulation; effectively “evict” the APT actor before successful exfiltration.
- Mark task complete.

### Task 2 — Conclusion (implicit)
- Recap: ATT&CK Navigator layers are a practical SOC / threat‑intel tool to profile known threat‑groups. Profiling an APT’s TTPs ahead of an intrusion lets you build targeted detections before an attack occurs.
- Key takeaway: Proactive threat‑intelligence using ATT&CK enables defenders to anticipate adversary behaviour rather than only reacting after a breach has already happened.

## What I Learned
- APT28 real‑world TTP profile: spear‑phishing (links / attachments) as primary initial‑access vector, PowerShell / cmd execution, rundll32 evasion, network sniffing via tcpdump, SMB lateral‑movement, targeting SharePoint for IP theft.
- ATT&CK Navigator layers condense threat‑group TTPs into one viewable layer for threat‑hunting and detection‑rule planning.
- A single ATT&CK technique can serve multiple purposes in the attack chain (e.g. spearphishing‑link for both recon and initial‑access).
- Threat‑intelligence work for SOC is not only post‑incident; you can profile adversaries *before* they hit your environment to build defensive controls.
- Mapping adversary techniques tells you exactly what log / telemetry sources you need to monitor (process logs, SMB connections, network capture activity etc).

## Useful Notes
No lab VM. Work is entirely web‑based with MITRE ATT&CK Navigator.

**Key APT28 techniques quick reference**
| ATT&CK Area | Technique / Tool |
|---|---|
| Recon / Initial Access | Spearphishing Link (T1598.003) |
| User Execution | Malicious File, Malicious Link |
| Execution | PowerShell, Windows Command Shell, rundll32.exe |
| Discovery | Network Sniffing (tcpdump) |
| Lateral Movement | SMB / Windows Admin Shares |
| Target for data theft | SharePoint repositories |
