# TryHackMe: Windows Fundamentals 1
> Room URL: https://tryhackme.com/room/windowsfundamentals1xbx
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Windows‑Basics‑GUI‑NTFS‑UAC‑Task‑Manager

## Room Goal
Beginner‑friendly Windows operating‑system fundamentals. Explore Windows editions, desktop/GUI components, NTFS filesystem features (permissions, ADS alternate data streams), critical `System32` directory, local user accounts & profiles, UAC (User Account Control), Control Panel / Settings, and Task Manager. Hands‑on Windows Server 2019 Standard lab VM, accessible via in‑browser view or RDP remote desktop.

## Prerequisites
- No prior Windows‑system administration knowledge required
- Deploy lab VM; RDP credentials:
  - Machine IP: `MACHINE_IP`
  - Username: `administrator`
  - Password: `letmein123!`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Windows Editions
- Room overview: Windows is the dominant OS for home and enterprise environments, making it a primary target for attackers. Covers history of major releases: XP → Vista → 7 → 8.x → Windows 10 → Windows 11.
- Desktop variants: Windows 11 Home vs Pro. **BitLocker encryption** is Pro‑edition exclusive (not available on Home).
- Server edition: Windows Server 2025.
- Lab VM runs **Windows Server 2019 Standard**.
- Microsoft end‑of‑support timeline for Windows 10 ends Oct 14 2025.
- Answer knowledge‑check question about Pro‑only encryption feature; mark task finished.

### Task 2 — Introduction to Windows
- Deploy lab VM; allow up to 3 minutes for boot‑up.
- Two access methods: embedded in‑browser view OR Remote Desktop (RDP) using supplied administrator credentials.
> Accept certificate warning when connecting over RDP.
- Mark task complete.

### Task 3 — The Desktop (GUI)
Breakdown of Windows GUI desktop components:
1. Desktop: shortcuts/files; right‑click for display / personalize wallpaper & themes
2. Start Menu: apps list, user account controls, power, settings gear icon
3. Search‑box (Cortana)
4. Task View: virtual desktops
5. Taskbar: running / pinned application icons
6. Toolbars
7. Notification‑Area (system tray, bottom‑right corner: clock, network, volume icons)

Lab notes:
- Right‑click taskbar to toggle visibility of Search box and Task‑View button.
- Notification‑area default icons: Clock, Network, Volume.
- Start‑menu: pin/unpin tiles, alphabetical app listing.
- Answer GUI‑related lab questions; mark task done.

### Task 4 — The File System
**NTFS (New Technology File System)** — modern Windows journaling filesystem, replaces older FAT16/FAT32.

NTFS key capabilities:
- Journaling for automatic filesystem repair after system failure
- Supports files larger than 4 GB
- Granular file/folder security permissions
- Folder/file‑level compression
- **EFS (Encryption File System)** file‑level encryption

NTFS standard permission set (files & folders):
1. Full control
2. Modify
3. Read & Execute
4. List folder contents
5. Read
6. Write

> View permissions: Right‑click file/folder → `Properties` → `Security` tab.

**Alternate Data Streams (ADS)**
- NTFS‑specific feature; every file has default `$DATA` stream. ADS allows multiple hidden data‑streams attached to single file.
- Windows File Explorer does **not** show ADS by default.
- Malware abuse: hide malicious payloads inside ADS. Legitimate use: marks files downloaded from internet zone.
- PowerShell can enumerate ADS streams.
- Answer NTFS definition question; mark task complete.

### Task 5 — The Windows\System32 Folders
- Windows system directory location typically `C:\Windows`. Environment variable: **`%windir%`** points to Windows install folder.
- `C:\Windows\System32` stores critical operating‑system binaries and utilities.
> Warning: Deleting or modifying files inside System32 can break Windows entirely. Many built‑in Windows tools reside in this directory.
- Answer environment‑variable question; mark task finished.

### Task 6 — User Accounts, Profiles, and Permissions
Two primary local Windows account types:
1. **Administrator**: full system modification privileges (create/delete users, change system‑wide settings, install software).
2. **Standard User**: only modify own user‑profile data; cannot make system‑wide changes or install programs.

User‑profile storage: `C:\Users\<Username>`. Profile folders created on user’s very first login, contains Desktop, Documents, Downloads, Pictures, Music etc.

**`lusrmgr.msc`** — Local Users and Groups Management snap‑in (run via Win+R Run dialogue):
- View / manage local users and local security groups.
- Users inherit permissions from groups they are members of; a user can belong to multiple groups.
- Built‑in Guest account for limited guest access to machine.

Lab workflow on VM:
1. Open `lusrmgr.msc` inspect existing local user accounts, group memberships, guest‑account description.
2. Answer user‑account lab questions; mark task done.

### Task 7 — User Account Control (UAC)
**UAC = User Account Control**, introduced starting with Windows Vista.
- Purpose: Even for users in Administrators group, sessions run **without elevated privileges** by default. When an action requires admin rights, UAC prompt appears to request user confirmation before elevation.
> Exception: Built‑in local Administrator account **bypasses UAC prompts by default**.
- Shield icon on program icons: indicates program will trigger UAC elevation prompt when launched.
- UAC mitigates malware persistence / system compromise by preventing silent privileged execution.
- Answer UAC‑definition question; mark task complete.

### Task 8 — Settings and the Control Panel
Two primary locations for Windows configuration:
1. **Settings**: Modern touch‑friendly configuration UI introduced Windows 8; primary modern configuration interface.
2. **Control Panel**: Legacy classic configuration tool; many advanced system settings still live here. Some Settings options redirect into Control‑Panel applets.

Control Panel → `Programs and Features` lists all installed software (publisher, version).
Lab workflow:
1. Open Control‑Panel, change view mode to **Small icons**. Scroll to note last‑listed applet.
- Answer Control‑Panel lab question; mark task finished.

### Task 9 — Task Manager
Task‑Manager shows running applications, processes, CPU/RAM resource utilization under Performance tab.
- Open methods: Right‑click taskbar → Task‑Manager; or keyboard shortcut **`Ctrl+Shift+Esc`**.
- Default opens in simplified view; click `More details` to reveal full advanced‑mode with process‑list and performance metrics.
> Further reading: “Core Windows Processes” TryHackMe room for explanation of critical Windows system processes.
- Answer keyboard‑shortcut question; mark task done.

### Task 10 — Conclusion
- Recap topics: Windows release history, desktop/GUI components, NTFS filesystem (permissions, ADS), `%windir%` / System32 folder, local user‑accounts / profiles / groups (`lusrmgr.msc`), UAC elevation prompts, Settings vs Control‑Panel, Task‑Manager for process & resource monitoring.
- Terminate lab VM; mark task complete.

## What I Learned
- Windows 11 Pro has exclusive BitLocker full‑disk encryption feature which Home edition lacks.
- Windows GUI building‑blocks: Desktop, Start‑Menu, Search‑box, Task‑View, Taskbar, Notification‑Area(system‑tray). Right‑click taskbar to toggle component visibility.
- **NTFS**: Journaling filesystem; supports large files, granular file‑folder permissions, compression, EFS file‑encryption. Alternate Data Streams (ADS) NTFS feature abused by malware to hide payloads, not visible in File Explorer.
- `%windir%` environment‑variable points to Windows install directory; `System32` holds critical OS binaries — do not delete files here.
- Local account types: Administrator (full system rights) vs Standard‑User (only own profile). User profiles stored under `C:\Users\<user>`.
- `lusrmgr.msc`: Local Users and Groups management console to audit users, groups, memberships and built‑in Guest account.
- **UAC(User Account Control)**: Elevation prompt for privileged operations; limits malware ability to silently make system‑wide changes. Built‑in Administrator account skips UAC prompts.
- Two configuration interfaces: modern **Settings** and legacy **Control Panel**. `Programs and Features` inside Control‑Panel lists installed applications.
- **Task‑Manager**: `Ctrl+Shift+Esc` shortcut; inspect running processes and hardware resource usage.

## Challenges & Observations
> - ADS (Alternate Data Streams) is a common Windows malware hiding technique; explorer does not show these streams natively, you need PowerShell or third‑party utilities to inspect.
> - Built‑in local Administrator account bypasses UAC, which creates security risk if compromised.
> - Accidental deletion inside System32 will break Windows operating‑system.
> - `lusrmgr.msc` is essential tool for IR to audit local Windows users and group membership on compromised hosts.

## Useful Notes
> Windows Fundamentals 1 Quick‑Reference
| Item | Details |
|---|---|
| RDP lab credentials | admin / `letmein123!` |
| Local user/group manager | `lusrmgr.msc` (Run dialogue Win+R) |
| Windows dir env‑var | `%windir%` |
| Task Manager hotkey | `Ctrl+Shift+Esc` |
| NTFS permissions | Full control, Modify, Read & Execute, List folder contents, Read, Write |
| UAC | User Account Control — privilege elevation prompt |

> NTFS special feature: Alternate Data Streams (ADS) — malware hiding vector.

## Personal Takeaways
> This room establishes core Windows knowledge required for blue‑team SOC and incident‑response work. Concepts like NTFS permissions, ADS, local user groups, UAC are frequently encountered when investigating compromised Windows endpoints. Knowing built‑in tools like `lusrmgr.msc` and Task‑Manager is foundational for triaging Windows hosts.
