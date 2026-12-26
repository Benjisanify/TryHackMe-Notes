# TryHackMe: Windows Fundamentals 2
> Room URL: https://tryhackme.com/room/windowsfundamentals2x0x
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Windows‑Admin‑Tools‑MSConfig‑UAC‑Registry‑Event‑Viewer

## Room Goal
Continue Windows system administration training following **Windows Fundamentals 1**. Explore built‑in Windows administrative utilities accessible from `msconfig` (System Configuration). Work with UAC configuration, Computer Management (`compmgmt.msc`), Task Scheduler, Event Viewer, Shared Folders, Device Manager, Disk Management, `msinfo32` System Information, `resmon` Resource Monitor, Command Prompt basics and Windows Registry Editor (`regedt32.exe`). Deployable Windows Server 2019 VM (RDP access) for hands‑on exploration of every tool.

## Prerequisites
- Completed **Windows Fundamentals 1**
- Basic familiarity with Windows GUI, users/groups, UAC
- Lab VM RDP credentials:
  - IP: `MACHINE_IP`
  - Username: `administrator`
  - Password: `letmein123!`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: This room covers many powerful built‑in Windows administrative troubleshooting utilities, most of which are accessible via `msconfig` (System Configuration) Tools tab. These tools are heavily used by system administrators and blue‑team IR analysts during Windows endpoint investigations.
- Learning Objectives:
  - Navigate System Configuration (`msconfig`) and its five tabs
  - Modify User Account Control (UAC) security levels
  - Use Computer Management (`compmgmt.msc`): Task Scheduler, Event Viewer, Shared Folders, Device Manager, Disk Management, Services
  - Gather system hardware/software data with `msinfo32` System Information
  - Inspect CPU/Disk/Memory/Network live metrics in `resmon` Resource Monitor
  - Practice core command‑prompt (`cmd`) network utilities (`hostname`, `whoami`, `ipconfig`, `netstat`, `net` suite)
  - Understand purpose & risks of Windows Registry / Registry Editor
- Start lab VM, connect with RDP; mark task finished.

### Task 2 — System Configuration and Advanced System Settings (`msconfig`)
`msconfig.exe` (System Configuration) is a startup‑diagnosis troubleshooting utility with five tabs:
1. **General**: Select startup mode — Normal / Diagnostic / Selective startup
2. **Boot**: Configure boot options, safe‑boot settings, timeout values
3. **Services**: List all system services (running / stopped). Can hide all Microsoft services to show third‑party services.
4. **Startup**: On Windows Server this tab has limited functionality. For user‑level startup items use `Win+R` → `shell:startup` open startup folder. Modern client Windows uses Task‑Manager Startup tab.
5. **Tools**: Launchpad for many built‑in Windows admin utilities. Each tool shows executable command path in "Selected command" box.

**Advanced System Settings**:
- Virtual Memory (page file): Additional RAM‑like disk‑backed memory when physical RAM fills up.
- Startup and Recovery: Configure system crash dump options on BSOD (Blue Screen of Death). Dump types: Automatic memory dump, Kernel dump, Small memory dump, Complete memory dump, None.

Lab workflow:
1. Launch `msconfig`, browse each tab, inspect third‑party services list.
2. Open Tools tab to view full executable command‑strings for system utilities.
3. Navigate Advanced System Settings to inspect page‑file and crash‑dump configuration.
4. Answer lab questions about services, registered license owner, tool executable commands.
- Mark task done.

### Task 3 — Change UAC Settings
User Account Control (UAC) four security slider levels:
1. **Always notify**: Highest security; notify for any system change by apps or user, desktop dims (secure desktop).
2. **Notify me only when apps try to make changes to my computer (Default)**: Alert on app changes; no alert for user‑initiated Windows‑settings edits.
3. **Notify me only when apps try to make changes — don’t dim the desktop**: Same alert logic, but secure‑desktop dimming disabled (reduced security).
4. **Never notify**: UAC fully disabled (not recommended).

Utility launch executable: `UserAccountControlSettings.exe`.
> IR note: Threat actors will try to lower or disable UAC to perform privileged operations without prompts.
- Answer executable‑name question; mark task complete.

### Task 4 — Computer Management (`compmgmt.msc`)
Computer Management (`compmgmt.msc`) is consolidated admin console split into three main sections:

#### System Tools
1. **Task Scheduler**: Create / view automated scheduled tasks (trigger on time, login‑on, logoff). Tasks can run executables/scripts. **Common attacker persistence vector!**
2. **Event Viewer**: Windows system audit log viewer. Five event types: `Error`, `Warning`, `Information`, `Success Audit`, `Failure Audit`. Main Windows logs: Application, Security, System. Critical source for IR investigations.
3. **Shared Folders**: View SMB shares, active sessions, open files. Default hidden admin shares `C$`, `ADMIN$`.
4. **Local Users and Groups**: Equivalent to `lusrmgr.msc` (covered in Windows Fundamentals 1).
5. **Performance → Performance Monitor (`perfmon`)**: Real‑time system performance metrics.
6. **Device Manager**: View, enable/disable hardware devices.

#### Storage
- **Disk Management**: Create, shrink, extend partitions; assign drive letters to volumes.

#### Services and Applications
- **Services**: Manage background Windows services. Each service has startup‑type: `Automatic` / `Manual` / `Disabled`. Inspect service executable path, status, log‑on‑as account.
- **WMI Control**: Windows Management Instrumentation configuration; `WMIC` command‑line tool is deprecated, replaced by PowerShell WMI cmdlets.

Lab workflow:
1. Open `compmgmt.msc`. Navigate Task Scheduler Library, inspect existing scheduled tasks.
2. Open Shared‑Folders to see hidden administrative shares.
3. Browse Services list inspect startup‑types and service executable paths.
4. Answer lab questions: `.msc` filename, scheduled‑task trigger‑time, hidden‑share‑name.
- Mark task finished.

### Task 5 — System Information (`msinfo32.exe`)
`msinfo32.exe` collects comprehensive hardware, component, software‑environment system data, split into three main sections:
1. **Hardware Resources**: Low‑level hardware resource assignments (IRQ, DMA etc).
2. **Components**: Installed hardware devices (network adapters, display, input devices). Built‑in search bar to filter for items like IP‑address.
3. **Software Environment**: System drivers, running tasks, loaded modules, **Environment Variables**, services, startup‑programs, OLE registration.

> Environment Variables store system‑wide configuration values e.g `ComSpec` points to `cmd.exe`, `WINDIR` Windows install directory.

Lab workflow:
1. Launch `msinfo32.exe`. Inspect System Summary, Components and Software‑Environment → Environment Variables.
2. Locate `System Name` value and `ComSpec` environment‑variable value.
3. Answer lab questions for executable‑name, system‑name, ComSpec value; mark task done.

### Task 6 — Resource Monitor (`resmon.exe`)
Resource Monitor gives granular real‑time system resource usage data: four primary tabs:
1. **CPU**: Processes, services, associated handles and modules
2. **Memory**: Physical‑memory allocation, hard faults statistics
3. **Disk**: Disk‑I/O activity per‑process, file‑level disk access
4. **Network**: Per‑process network connections, TCP/UDP statistics

Additional capabilities: kill unresponsive processes, analyse file‑locking conflicts, filter processes. Useful for troubleshooting slow system performance and investigating suspicious process resource consumption during IR.
- Answer executable‑name question; mark task complete.

### Task 7 — Command Prompt (`cmd.exe`)
Core Windows command‑line utilities:
1. `hostname`: print computer hostname
2. `whoami`: print currently‑logged‑on user
3. `ipconfig`: view network‑adapter IP configuration; `ipconfig /all` gives full detailed information
4. `cls`: clear command‑prompt screen
5. `netstat`: view TCP/UDP connections and protocol statistics
6. `net help <subcommand>`: get help for net‑suite tools (`net user`, `net localgroup`, `net share`, `net session`). `/?` does **not** work for `net` commands, must use `net help`.

> In `msconfig` Tools tab, Internet Protocol Configuration full launch‑command: `C:\Windows\System32\cmd.exe /k %windir%\system32\ipconfig.exe`.
- Answer lab questions for full ipconfig launch‑command and `/all` flag; mark task finished.

### Task 8 — Registry Editor
**Windows Registry**: Central hierarchical system configuration database. Stores user profiles, installed‑application settings, hardware‑info, port‑configuration, boot‑parameters, file‑associations. Windows constantly reads registry during runtime.

> ⚠️ Warning: Incorrect registry edits can break Windows operating‑system.
Launch editor executable: `regedt32.exe` (Registry Editor). Attackers abuse registry keys for persistence (run‑keys etc.) during Windows compromise scenarios.
- Answer executable‑name question; mark task done.

### Task 9 — Conclusion
- Recap all administrative utilities covered:
  - `msconfig` System Configuration: startup‑diagnosis and tool‑launchpad
  - UAC security‑level adjustment (`UserAccountControlSettings.exe`)
  - `compmgmt.msc` Computer Management: Task‑Scheduler(persistence!), Event‑Viewer(logs), Shared‑Folders, Services, Disk‑Management
  - `msinfo32.exe` System‑Information for hardware & software inventory
  - `resmon.exe` Resource‑Monitor for live resource‑usage investigation
  - `cmd.exe` command‑prompt basic network commands (`ipconfig /all`, `netstat`, `net help`)
  - `regedt32.exe` Registry Editor (system configuration database, persistence vector)
- These tools are essential for Windows sys‑admin and blue‑team incident‑response work.
- Reading‑only conclusion task; mark finished.

## What I Learned
- `msconfig.exe` System‑Configuration utility has five tabs General / Boot / Services / Startup / Tools. Tools tab gives direct launch‑strings for many built‑in Windows admin tools. Windows‑Server has limited Startup tab functionality; use `shell:startup` to inspect user‑level startup items.
- Advanced‑System‑Settings controls page‑file(virtual‑memory) and BSOD crash‑dump behaviour.
- UAC four security slider‑levels; disabling UAC reduces system security, threat actors may attempt to tamper these settings.
- `compmgmt.msc` Computer‑Management consolidates many system‑administration functions:
  - **Task Scheduler**: major attacker persistence vector, can run programs/scripts on triggers (time/login).
  - Event‑Viewer stores audit logs; five event types Error/Warning/Information/Success‑Audit/Failure‑Audit; primary IR evidence‑source.
  - Shared‑Folders reveals default hidden admin shares like `C$` and `ADMIN$`.
  - Services can have startup‑type: Automatic / Manual / Disabled; inspect executable‑paths for malicious service detection.
- `msinfo32.exe` System‑Information gathers full hardware‑software inventory, inspect environment‑variables such as `ComSpec` and `WINDIR`.
- `resmon.exe` Resource‑Monitor gives granular real‑time CPU / Memory / Disk‑IO / Network per‑process metrics for performance‑triage and threat‑hunting.
- `cmd.exe` commands: `hostname`, `whoami`, `ipconfig /all` for full network details; `net help` to get help for net‑suite utilities.
- Windows Registry (`regedt32.exe`) is central configuration database; attackers abuse registry keys for persistence. Manual registry changes carry high risk of OS corruption.

## Challenges & Observations
> - Task Scheduler is one of most common Windows persistence mechanisms for threat‑actors; always audit scheduled‑tasks during IR investigation.
> - Event‑Viewer Security log (Success / Failure Audit events) is critical for investigating login‑related compromises.
> - Hidden administrative shares (`C$`, `ADMIN$`) exist by‑default on Windows; mis‑configured permissions can expose entire drives over SMB network.
> - Editing Windows Registry manually is dangerous; bad edits can render Windows unbootable.

## Useful Notes
> Windows Fundamentals 2 Cheat‑Sheet
```bash
# System Configuration
msconfig.exe

# UAC Settings
UserAccountControlSettings.exe

# Computer Management
compmgmt.msc

# System Information
msinfo32.exe

# Resource Monitor
resmon.exe

# Registry Editor
regedt32.exe

# Useful cmd commands
hostname
whoami
ipconfig /all
cls
netstat
net help user
```
> Important Environment‑Variables
| Variable | Value Example |
|---|---|
| `ComSpec` | `%SystemRoot%\system32\cmd.exe` |
| `WINDIR` | `C:\Windows` |

> Lab VM RDP credentials
- User: `administrator`
- Password: `letmein123!`

## Personal Takeaways
> This room introduces many critical built‑in Windows administrative utilities that SOC and IR analysts will use on compromised Windows endpoints. Task‑Scheduler, Windows Event‑Viewer, Services, and Windows Registry are high‑value locations to hunt for attacker persistence artefacts during incident‑response investigations.
