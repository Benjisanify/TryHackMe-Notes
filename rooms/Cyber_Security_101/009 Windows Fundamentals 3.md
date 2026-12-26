# TryHackMe: Windows Fundamentals 3
> Room URL: https://tryhackme.com/room/windowsfundamentals3xzx
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Windows‑Security‑Defender‑Updates‑BitLocker‑VSS

## Room Goal
Third entry of the Windows Fundamentals series. Explore built‑in native Windows security capabilities: Windows Update patching workflow, Windows Security (Microsoft Defender) dashboard, virus‑threat real‑time protection, Windows Defender Firewall network profiles, App & Browser Control / SmartScreen, Device Security (TPM hardware security), BitLocker full‑disk encryption and Volume Shadow Copy Service (VSS). Hands‑on deployable Windows VM for exploration.

## Prerequisites
- Completed **Windows Fundamentals 1 & 2**
- Basic Windows GUI knowledge
- Lab VM RDP credentials:
  - IP: `MACHINE_IP`
  - Username: `administrator`
  - Password: `letmein123!`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Native Windows includes many built‑in security tools to protect endpoints against vulnerabilities, malware, data‑loss and theft. This room covers patching, antivirus, firewall, hardware security, disk‑encryption and backup‑snapshot technology.
- Learning Objectives:
  - Understand Windows Updates patching & definition‑update workflow
  - Navigate Windows Security dashboard and its 4 main protection areas
  - Understand Microsoft Defender real‑time threat‑protection
  - Learn Windows Defender Firewall three network‑profiles (Domain / Private / Public)
  - App & Browser Control with SmartScreen for untrusted applications
  - Device Security: TPM (Trusted Platform Module) hardware security processor
  - BitLocker full‑disk encryption, TPM‑requirements and USB startup‑key fallback
  - Volume Shadow Copy Service (VSS): shadow‑copy snapshots for backups / recovery
- Start lab VM and connect with RDP; mark task finished.

### Task 2 — Windows Updates
Windows Updates delivers multiple update categories for Windows systems:
1. **Quality updates**: OS security patches, bug‑fixes
2. **Feature updates**: Major new Windows version functionality
3. **Definition updates**: Antivirus / threat‑intelligence signature updates for Microsoft Defender

Lab workflow:
1. Open Windows Update → **View update history**
2. Inspect `Definition Updates` entry for installed Defender signature packages
> Lab question: Two definition updates were installed on `5/3/2021`.
- Answer lab question; mark task done.

### Task 3 — Windows Security
Windows Security is the central dashboard consolidating Windows native security features. Four main protection‑areas:
1. **Virus & threat protection**: Microsoft Defender antivirus engine
2. **Firewall & network protection**: Windows Defender Firewall
3. **App & browser control**: SmartScreen application reputation filtering
4. **Device security**: Hardware‑level security features (TPM, Memory Integrity / Core Isolation)

Status colour indicators:
- 🟢 Green: Good / no action needed
- 🟡 Yellow: Warning / recommendation
- 🔴 Red: Requires immediate attention

> On lab VM, **Virus & threat protection** shows red status requiring immediate attention.
- Answer lab question; mark task complete.

### Task 4 — Virus & threat protection
Microsoft Defender antivirus core capabilities:
- **Real‑time protection**: Constant background on‑access scanning for malware (critical security feature). On lab VM this setting is turned off.
- Quick / Full custom threat scans
- Threat history review of detected infections
- Definition‑update management

> Lab question: `Real‑time protection` is disabled on VM, leaving device vulnerable.
> IR note: Malware frequently attempts to disable real‑time protection to evade detection.
- Answer lab question; mark task finished.

### Task 5 — Firewall & network protection
Windows Defender Firewall uses three distinct network profiles applied automatically based on connected network:
1. **Domain**: Connected to corporate Active Directory domain environment
2. **Private**: Trusted local network e.g home Wi‑Fi
3. **Public**: Untrusted open networks (airport / coffee‑shop Wi‑Fi). Most restrictive profile, default for unknown networks.

> Lab question: Airport Wi‑Fi will activate **Public network** firewall profile.
- Answer lab question; mark task done.

### Task 6 — App & browser control
Powered by **SmartScreen**: Reputation‑based security filter.
- Blocks untrusted / low‑reputation downloaded applications from internet.
- Works for Microsoft Edge browser and file‑system downloaded executables.
- Mitigates against running unknown potentially‑malicious installers.
> No lab question; read overview, mark task complete.

### Task 7 — Device security
Device security exposes hardware‑rooted security capabilities:
1. **TPM (Trusted Platform Module)**: Dedicated hardware security‑processor chip on motherboard. Stores encryption keys, certificates, platform measurements. Required for optimal BitLocker operation.
2. **Core Isolation / Memory Integrity**: Hyper‑V‑based virtualisation‑enforced memory protection to defend against kernel‑mode malware exploits.

> Lab question: Expand security‑processor details; TPM = **Trusted Platform Module**.
- Answer lab question; mark task finished.

### Task 8 — BitLocker
BitLocker is Windows built‑in full‑disk encryption, protects data if laptop/drive is lost or stolen.
- **Best‑practice**: Requires **TPM 1.2 or newer**. TPM stores encryption key securely on hardware.
- Systems **without TPM 1.2+**: Must use a **USB startup key**; USB drive must be inserted on system boot‑up to unlock encrypted volume.

> Lab question: On systems missing TPM 1.2+, user must insert a **USB startup key**.
- Answer lab question; mark task done.

### Task 9 — Volume Shadow Copy Service (VSS)
**VSS = Volume Shadow Copy Service**: Windows service that creates point‑in‑time filesystem snapshots ("shadow copies").
- Enables backups of running applications **without stopping services**.
- Users can restore older versions of files/folders from snapshots.
> IR / Blue‑team note: Ransomware malware often targets and deletes VSS shadow copies to eliminate victim file‑recovery options. Critical to maintain offline backups separate from VSS.

> Lab question: Expand definition; full name is **Volume Shadow Copy Service**.
- Answer lab question; mark task complete.

### Task 10 — Conclusion
- Recap room topics:
  - Windows Updates: OS patches, feature‑updates, Defender definition‑updates
  - Windows Security dashboard four major sections: Virus&Threat‑Protection, Firewall, App‑Browser‑Control(SmartScreen), Device‑Security(TPM/Core‑Isolation)
  - Defender real‑time‑protection; three firewall network‑profiles (Domain / Private / Public)
  - BitLocker full‑disk‑encryption; TPM hardware security and USB startup‑key fallback
  - VSS Volume Shadow Copy Service for point‑in‑time filesystem snapshots; ransomware commonly deletes shadow‑copies
- Reading‑only conclusion task; mark finished.

## What I Learned
- **Windows Updates**: Three categories — quality security patches, feature updates, Defender antivirus definition‑updates. View update‑history to inspect installed signature‑packages.
- Windows Security dashboard status colours: green ok, yellow warning, red urgent action‑required. Four main functional sections.
- Microsoft Defender antivirus: **Real‑time protection** is critical background on‑access malware‑scanning; adversaries will attempt to disable it for evasion.
- Windows Defender Firewall three profiles: Domain(corp AD), Private(home trusted), Public(airport/coffee‑shop untrusted, strictest).
- App & Browser Control backed by SmartScreen, blocks low‑reputation downloaded executables.
- **TPM (Trusted Platform Module)**: Hardware security‑processor for key storage, foundational for BitLocker disk‑encryption.
- BitLocker full‑disk‑encryption protects lost/stolen drives. Without TPM 1.2+, system requires USB startup‑key inserted on boot to unlock disk.
- **VSS (Volume Shadow Copy Service)**: Creates point‑in‑time filesystem snapshots for file‑version‑recovery without stopping running apps. Ransomware frequently erases shadow‑copies to prevent recovery; always maintain offline backups.

## Challenges & Observations
> - Example: Malware/ransomware will try to disable Defender real‑time‑protection and delete VSS shadow‑copies to block victim recovery options. These are key IR hunting indicators on compromised Windows hosts.
> - Public network firewall profile is most restrictive and should be used for all unknown open Wi‑Fi connections.
> - BitLocker without TPM requires physical USB‑key at boot‑time; inconvenient for end‑users, TPM hardware is strongly recommended.
> - VSS snapshots are not a replacement for offline backups; ransomware can target and destroy shadow‑copies.

## Useful Notes
> Windows Fundamentals 3 Cheat‑Sheet
| Item | Summary |
|---|---|
| Windows Update | OS patches, feature‑updates, Defender definition‑updates |
| Windows Security dashboard | Virus&Threat‑Protection / Firewall / App‑Browser‑Control / Device‑Security |
| Real‑time protection | Defender on‑access background malware scan (target of malware) |
| Firewall Profiles | Domain (corporate), Private (home), Public (untrusted open Wi‑Fi) |
| SmartScreen | Reputation‑based filter blocks untrusted downloaded apps |
| TPM | Trusted Platform Module hardware security‑processor |
| BitLocker | Full‑disk encryption; TPM preferred, else USB startup‑key |
| VSS | Volume Shadow Copy Service, creates filesystem point‑in‑time snapshots |

> Lab VM RDP credentials
- User: `administrator`
- Password: `letmein123!`

## Personal Takeaways
> This room covers the native built‑in Windows security stack. As a blue‑team analyst you will frequently investigate changes to Defender real‑time‑protection, missing VSS shadow‑copies and BitLocker disk‑encryption status during Windows endpoint IR cases. These native Windows controls are foundational layers of defence‑in‑depth for every Windows machine.
