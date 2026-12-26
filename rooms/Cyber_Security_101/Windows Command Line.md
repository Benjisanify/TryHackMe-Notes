# TryHackMe: Windows Command Line
> Room URL: https://tryhackme.com/room/windowscommandline
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Windows‑CMD‑Command‑Prompt‑CLI

## Room Goal
Master the Windows Command Prompt (`cmd.exe`). Learn essential built‑in commands for system information, network troubleshooting, file‑and‑directory management, plus process/task administration. Connect to the Windows VM over SSH from AttackBox. These CLI skills are essential for both blue‑team IR investigation and red‑team enumeration on Windows hosts.

## Prerequisites
- Completed Windows & AD Fundamentals module
- Basic understanding of Windows operating‑system concepts
- Lab connection details:
  - Connect from TryHackMe AttackBox via SSH
  - Username: `user`
  - Password: `Tryhackme123!`
  - Target: `ssh user@MACHINE_IP`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Graphical GUIs are intuitive, but command‑line interfaces offer advantages: lower resource consumption, easy scripting/automation, reliable remote‑management over slow links. This room teaches practical `cmd.exe` commands used daily by sysadmins and security analysts.
- Learning Objectives:
  - Retrieve basic system information from command‑line
  - Perform network troubleshooting with built‑in CLI tools
  - Navigate and manage files & directories
  - List, filter and terminate running system processes
- Start AttackBox and deploy target Windows VM, establish SSH connection; mark task finished.

### Task 2 — Basic System Information
- `set` — View environment variables including system `Path` (directories Windows searches to run executables).
- `ver` — Print Windows OS version string.
- `systeminfo` — Detailed full system summary: hostname, OS name, build, processor, memory, hotfixes.
- `driverquery` — List installed device drivers. Use pipe `| more` for page‑by‑page scrolling output.
- `help <command>` — Show help info for specified command.
- `cls` — Clear the command‑prompt terminal screen.

> Pipe operator `| more` splits long output; press space for next page, `Ctrl+C` to exit pager view.
- Complete knowledge‑check questions; mark task done.

### Task 3 — Network Troubleshooting
**Network configuration commands**
1. `ipconfig` — Show basic IP, subnet‑mask, gateway info for network adapters.
2. `ipconfig /all` — Extended output: DHCP status, MAC‑address, DNS‑servers, lease timestamps.

**Connectivity & route testing**
1. `ping <target>` — Send ICMP echo‑requests; test reachability and round‑trip‑time statistics.
2. `tracert <target>` — Trace‑route, list each network hop along path to destination.

**DNS & connection inspection**
1. `nslookup <domain> [dns‑server]` — DNS lookup, optionally specify alternate DNS resolver.
2. `netstat` — Show network connections and listening sockets.
    - `-a`: show all connections + listening ports
    - `-b`: show executable binary associated with each connection
    - `-o`: show PID(process‑ID) for each connection
    - `-n`: numerical output (no DNS hostname resolution)
    - Common combined usage: `netstat -abon`

Lab workflow:
1. Execute each network command against lab VM.
2. Inspect adapters, connections, PIDs and associated program names.
- Answer network‑related lab questions; mark task complete.

### Task 4 — File and Disk Management
**Directory navigation**
- `cd` — Without arguments prints current working directory.
- `cd <folder>` — Change directory.
- `cd ..` — Move up one parent directory.
- `dir` — List contents of current directory.
  - `dir /a` — Include hidden and system files
  - `dir /s` — Recursively list files in current directory + all sub‑folders
- `tree` — Visual ASCII tree‑view of directory hierarchy.

**Folder operations**
- `mkdir <dirname>` — Make / create new directory
- `rmdir <dirname>` — Remove / delete directory

**File operations**
- `type <file.txt>` — Output contents of text‑file to terminal (analogous to Linux `cat`)
- `more <file.txt>` — Paged viewer for long text files; space advances page, Enter advances line.
- `copy source.ext dest.ext` — Copy files
- `move source.ext dest.ext` — Move or rename files
- `del` / `erase <filename>` — Delete files
- Wildcard `*` to operate on groups of matching files e.g `copy *.txt C:\MyFolder`

Lab workflow:
1. Navigate filesystem with `cd`, `dir`, `tree`.
2. Create folders with `mkdir`, delete with `rmdir`.
3. View, copy, move and delete text files.
4. Use wildcards to select multiple file extensions.
- Answer file‑system investigative lab questions; mark task finished.

### Task 5 — Task and Process Management
- `tasklist` — List all running processes; shows Image‑Name, PID, memory‑usage.
- Filter output: `tasklist /FI "imagename eq sshd.exe"` — `/FI` = filter, match image name.
- `taskkill /PID <number>` — Terminate process by Process‑ID.

> IR note: During incident‑response you will use `tasklist` to enumerate suspicious running malware processes and obtain PID for `taskkill`.
- Complete process‑management questions; mark task done.

### Task 6 — Conclusion
Additional useful commands mentioned for further study:
- `chkdsk` — Check disk volumes for filesystem errors
- `driverquery` — Enumerate device drivers
- `sfc /scannow` — Scan & repair corrupted Windows system files

> Most Windows commands accept `/?` flag to bring up built‑in help documentation.
> Remember `command | more` for paging long output, works for command output and reading text‑files.
- Reading‑only conclusion task; mark finished.

## What I Learned
- `cmd.exe` advantages: lightweight, script‑able, suitable for slow remote SSH access to Windows machines.
- **System info commands**:
  - `ver` OS version; `set` environment variables; `systeminfo` full system inventory; `driverquery` drivers; `cls` clear screen.
  - Use `| more` to paginate very long command output.
- **Network toolkit**:
  - `ipconfig` / `ipconfig /all` for network adapter details.
  - `ping` test ICMP reachability; `tracert` trace network hops.
  - `nslookup` DNS queries; `netstat -abon` view connections, PID, associated executables.
- **File‑directory handling**:
  - `cd`, `dir`, `tree` for navigation and listing. `/a` show hidden files; `/s` recursive listing.
  - `mkdir` create folder; `rmdir` remove folder.
  - `type` view file contents; `more` paged reading.
  - `copy`, `move`, `del/erase` for file manipulation; `*` wildcard for bulk file‑operations.
- **Process management**:
  - `tasklist` list running programs; `/FI` filter for specific image‑name.
  - `taskkill /PID` terminate a process given its PID number.
- General tip: append `/?` to nearly any Windows command to read built‑in help reference.

## Challenges & Observations
> - `netstat -abon` is extremely valuable for IR: you can map open ports → PID → actual executable name to spot suspicious network‑aware malware.
> - `type` is Windows equivalent of Linux `cat` for dumping text‑files to console.
> - `/FI` filter flag for `tasklist` lets you avoid scrolling through hundreds of unfiltered process entries.
> - SSH access to Windows gives you pure `cmd` shell without GUI; all investigation must rely on command‑line utilities.

## Useful Notes
> Windows Command‑Prompt Cheat‑Sheet
```cmd
:: System Info
ver
set
systeminfo
driverquery | more
cls

:: Network
ipconfig
ipconfig /all
ping example.com
tracert example.com
nslookup example.com
netstat -abon

:: Files & Directories
cd
dir
dir /a
dir /s
tree
mkdir testdir
rmdir testdir
type file.txt
more file.txt
copy src.txt dest.txt
move src.txt dest.txt
del file.txt

:: Process management
tasklist
tasklist /FI "imagename eq sshd.exe"
taskkill /PID 1234
```
> Lab SSH credentials
- User: `user`
- Password: `Tryhackme123!`
- Connect: `ssh user@MACHINE_IP`

## Personal Takeaways
> Command‑Prompt skills are critical when you only have remote CLI‑only access to a Windows host (SSH or reverse shells). Both blue‑team IR and red‑team enumeration heavily rely on these native built‑in tools; no extra software is required to gather system, network, file and process evidence.
