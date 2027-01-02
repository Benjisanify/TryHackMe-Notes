# TryHackMe: Snort Challenge - Live Attacks
> Room URL: https://tryhackme.com/room/snortchallenges2
> Date completed: 2026‑12‑24
> Difficulty: Medium
> Category: Blue Team / NIDS‑IPS‑Snort / Network‑Defense / SAL1 Prep

## Room Goal
Practical hands‑on Snort lab, working against **live simulated network attacks** (not static PCAP files). You operate Snort both as NIDS (detection‑only) and IPS (active packet‑drop/reject). You will sniff live traffic to discover attack signatures, write custom Snort rules, deploy them in IPS‑mode to block active threats and retrieve challenge flags on the VM desktop. This is the sequel to *Snort Challenge – The Basics*. Deploy the provided Linux VM for all scenarios.

## Prerequisites
- Completed **Snort Challenge – The Basics** (`snortchallenges1`)
- Basic Linux CLI skills
- Understand Snort rule syntax: `action proto src src‑port -> dst dst‑port (msg: "..."; sid:; rev:; )`
- Know Snort run‑modes: sniffer mode, logger mode, IDS/IPS mode (`‑Q --daq afpacket` for IPS inline drop capability)
- VM deployed; Snort pre‑installed; custom local rules file path: `/etc/snort/rules/local.rules`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Previous Snort room worked with static PCAP files. Here you face **live, generating attack traffic**. Your workflow for each scenario:
  1. Run Snort in sniffer / logger mode to observe live malicious traffic and identify attack characteristics (IP, port, protocol, payload).
  2. Write a custom Snort rule (`alert` for testing; `drop`/`reject` for IPS blocking).
  3. Test your rule with console output (`‑A console`).
  4. Run Snort in **IPS inline mode** (`‑Q --daq afpacket -A full`) to actively block the attack. Let it run ~60 seconds. When attack is successfully mitigated, a `flag.txt` appears on VM desktop.
- Learning Objectives:
  - Distinguish Snort NIDS (alert‑only) vs IPS (active drop/reject) operation
  - Analyse live network traffic to fingerprint active attacks
  - Construct functional `drop`/`reject` Snort IPS rules
  - Validate rule effectiveness against real‑time attack streams
- Read intro text, mark task finished.

### Task 2 — Scenario 1 | Brute‑Force
- Live attack: SSH brute‑force (target service TCP port 22). Single attacking source IP floods repeated SSH connection attempts.

**Lab workflow:**
1. Run sniffer mode to capture live traffic:
    ```bash
    sudo snort -devX -l .
    ```
2. Examine captured logs; identify attacker source‑IP, target service SSH / port 22.
3. Edit local rules file:
    ```bash
    sudo gedit /etc/snort/rules/local.rules
    ```
4. Write `drop` or `reject` rule targeting this brute‑force traffic. Example rule template:
    ```
    drop tcp ATTACKER_IP any -> any 22 (msg:"SSH brute‑force traffic dropped"; sid:100001; rev:1;)
    ```
5. Test rule:
    ```bash
    sudo snort -c /etc/snort/rules/local.rules -A console
    ```
6. Launch full IPS inline‑mode:
    ```bash
    sudo snort -c /etc/snort/rules/local.rules -q -Q --daq afpacket -i eth0:eth1 -A full
    ```
7. Leave running for ~60 seconds. Once brute‑force is blocked, `flag.txt` appears on desktop. Retrieve flag.
- Answer scenario‑1 questions: targeted service, protocol / port used, submit flag; mark task complete.

### Task 3 — Scenario 2 | Reverse‑Shell
- Live attack: Metasploit‑style reverse shell outbound traffic over **TCP 4444** (common reverse‑shell port). Compromised host connects outwards to attacker’s listener port 4444.

**Lab workflow:**
1. Again run sniffer/logger mode to inspect live traffic; spot traffic to/from port 4444 and shell‑like payload content.
2. Edit `local.rules`. Build a `drop` rule matching port 4444 bidirectional traffic:
    ```
    drop any any <> any 4444 (msg:"Reverse‑shell port‑4444 traffic dropped"; sid:100002; rev:1;)
    ```
    > The `<>` operator matches traffic in **both directions** (source ↔ destination).
3. Test rule with `-A console`.
4. Execute Snort inline IPS‑mode (`‑Q --daq afpacket`), run ~60 seconds. When reverse‑shell traffic is blocked, second `flag.txt` appears on desktop. Grab flag.
- Answer scenario‑2 questions and submit flag; mark task finished.

### Task 4 — Scenario 3 | Web‑Attack
- Live attack: Malicious HTTP web‑attack against web service running on the VM.
1. Capture live traffic, identify HTTP attack patterns (request‑paths, payload signatures).
2. Write custom Snort `drop` rule matching the malicious HTTP payload / request characteristics.
3. Test rule, then run Snort in IPS inline mode. Wait for flag file to populate on desktop.
4. Retrieve flag, answer questions, mark task complete.

### Task 5 — Scenario 4 | Malware Beacon
- Live attack: Malware periodic outbound beaconing traffic to attacker‑controlled C2 server.
1. Sniff live traffic, spot repeating beacon‑pattern communications.
2. Write Snort drop rule for the beacon signature.
3. Deploy via IPS‑mode; hold for ~60 seconds. Collect final flag from desktop.
4. Answer scenario‑4 questions; mark task done.

### Task 6 — Conclusion
- Recap key learnings:
  - `alert` = NIDS detection‑only (log alert, no packet modification). `drop`/`reject` = IPS inline‑mode, actively discard network packets.
  - `‑Q --daq afpacket` enables Snort inline IPS‑functionality (required for dropping live traffic). Without this flag Snort works only as a passive sensor.
  - Workflow pattern: **observe live traffic → fingerprint attack → write rule → test → deploy IPS → validate mitigation**.
  - Each scenario will generate `flag.txt` on desktop **only after traffic is successfully blocked for sufficient time**. If no flag appears, debug your rule syntax / IPS runtime arguments.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Difference between Snort NIDS (passive alerting) and IPS (active inline packet dropping). Critical CLI flag for IPS: `‑Q --daq afpacket`.
- Rule action keywords: `alert` (detect‑only), `drop` (discard packet), `reject` (discard + send reset).
- The bidirectional operator `<>` matches traffic in **both directions**, very useful for reverse‑shell port‑4444 rules.
- Practical workflow for live‑attack mitigation: sniff and observe first, do not guess signatures. Test rule in console mode before enabling inline IPS.
- Flag‑generation logic depends on sustained block; bad rule syntax / missing DAQ IPS flags results in no flag file created on VM desktop.
- Common attack signatures seen: SSH brute‑force TCP 22, Metasploit reverse‑shell TCP 4444, HTTP web‑attacks, malware beaconing C2 callbacks.

## Useful Notes
> Snort important commands & paths
> - Rules file: `/etc/snort/rules/local.rules`
> - Sniffer mode: `sudo snort -devX`
> - Test rule console output: `sudo snort -c /etc/snort/rules/local.rules -A console`
> - IPS inline mode (drop packets): `sudo snort -c /etc/snort/rules/local.rules -q -Q --daq afpacket -i eth0:eth1 -A full`
> - `<>` operator = bidirectional traffic matching.
