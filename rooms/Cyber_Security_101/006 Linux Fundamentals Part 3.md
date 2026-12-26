# TryHackMe: Linux Fundamentals Part 3
> Room URL: https://tryhackme.com/room/linuxfundamentalspart3
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Linux‑CLI‑Editors‑Processes‑Cron‑Packages‑Logs

## Room Goal
Final chapter of the Linux Fundamentals series. Learn terminal‑based text editors, handy system utilities, process management, task automation with `cron`, Linux package managers, and system log fundamentals. Hands‑on deployable Linux VM for all practical exercises. These skills are heavily used for incident response, SOC work and penetration‑testing.

## Prerequisites
- Completed **Linux Fundamentals Part 1 & Part 2**
- Comfortable with SSH access, filesystem navigation, file permissions, `grep` / `find` / piping
- Deploy lab VM and connect via SSH.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Build upon previous Linux knowledge. This room covers editing files inside terminal, process monitoring, scheduled cron jobs, package management and system logs. Many of these concepts appear during security investigations, privilege escalation and system administration work.
- Learning Objectives:
  - Use terminal‑based text editors `nano` and `vim`
  - Work with helpful command‑line utilities (`wc`, `sort`, `cut`, `uniq`, `diff`, `tar`)
  - View and manage running system processes
  - Automate recurring tasks with `cron` scheduled jobs
  - Understand package management for installing / removing software
  - Explore Linux system logs locations and basic log‑viewing
- Read introduction; mark task finished.

### Task 2 — Deploy Your Linux Machine
- Start lab VM, wait for full boot. Record machine IP and credentials. Connect via SSH or use TryHackMe in‑browser terminal.
> Note: You will modify files, create cron jobs, inspect processes and logs on this VM.
- Mark task complete.

### Task 3 — Terminal Text Editors
Two primary terminal‑based editors for editing files without GUI:

1. **nano** — beginner‑friendly simple editor
    ```bash
    nano myfile.txt
    ```
    - Keyboard shortcuts shown at bottom of screen: `Ctrl+O` save, `Ctrl+X` exit, `Ctrl+W` search text.

2. **vim (vi)** — powerful but steep learning‑curve editor
    ```bash
    vim myfile.txt
    ```
    - Two modes: Normal mode and Insert mode.
    - Press `i` to enter insert‑mode for typing text.
    - Press `Esc` back to normal mode.
    - `:w` write/save changes; `:q` quit; `:wq` save and exit; `:q!` quit discard changes.

> Security note: Attackers often use these editors to modify config files or create backdoors on compromised Linux servers.

Lab workflow:
1. Open and edit files with `nano`, save and exit.
2. Practice basic `vim` workflow (insert / escape / save / quit).
3. Answer editor‑related lab questions; mark task done.

### Task 4 — General / Useful Utilities
Collection of common CLI utilities for text‑processing, file‑archiving and comparison, frequently combined with pipe `|`.

| Command | Purpose | Example |
|---|---|---|
| `wc` | Word / line / character count; `-l` count lines | `wc -l logfile.txt` |
| `sort` | Sort input lines alphabetically / numerically | `cat list.txt | sort` |
| `cut` | Extract specific columns / fields from text | `cut -d':' -f1 /etc/passwd` |
| `uniq` | Remove duplicate adjacent lines (often pair with sort) | `sort list.txt | uniq` |
| `diff` | Compare two files, show line‑level differences | `diff file1.txt file2.txt` |
| `tar` | Archive / extract `.tar` / `.tar.gz` compressed bundles | `tar -zcvf output.tar.gz folder/` |

Lab workflow:
1. Practice each utility individually.
2. Chain commands together using pipe `|` to manipulate output.
3. Solve lab questions by counting, cutting, sorting data from provided files.
- Complete utility‑exercise questions; mark task complete.

### Task 5 — Processes 101
Every running program on Linux is a **process**, assigned unique PID (Process ID).

Process viewing commands:
1. `ps` — list current shell processes
    - `ps aux` full detailed listing of **all system‑wide running processes** (user, PID, CPU, memory, command)
2. `top` — interactive real‑time process monitor (live CPU/memory usage). Press `q` to quit.
3. `kill <PID>` — send termination signal to process ID. `kill -9 <PID>` force‑kill unresponsive process.

Key concepts:
- **PID**: Unique numeric process identifier
- Parent / Child process relationships
- Process ownership: which user account is running the process.
> IR relevance: During incident‑response you use `ps aux` / `top` to spot suspicious malicious processes / backdoors on compromised hosts.

Lab workflow:
1. Run `ps`, `ps aux` to inspect process table.
2. Launch `top` to view live resource consumption, exit with `q`.
3. Identify PIDs for target running programs; practice killing processes.
4. Answer PID / process‑related lab questions; mark task finished.

### Task 6 — Maintaining Your System: Automation (Cron)
`cron` is Linux built‑in job scheduler for running commands/scripts on repeating schedule. User‑specific cron tables edited via `crontab -e`.

Crontab time format (5 fields):
```
# m     h      dom     mon     dow
# min   hour  day‑of‑month month day‑of‑week
  *      *       *        *       *    command‑to‑run
```
Special symbols:
- `*` = match every possible value
- `,` separate multiple values
- `-` range of values
- `/` step interval

Useful crontab commands:
```bash
crontab -e    # edit current‑user cron jobs
crontab -l    # list existing cron jobs for current user
crontab -r    # remove all cron jobs for current user
```
System‑wide cron directories:
- `/etc/crontab` system‑wide crontab
- `/etc/cron.daily/`, `/etc/cron.hourly/`, `/etc/cron.weekly/` pre‑defined schedule folders

> Security note: Cron jobs are a very common persistence vector for attackers on Linux; always review crontabs during IR.

Lab workflow:
1. List existing cron entries with `crontab -l`.
2. Edit crontab with `crontab -e`, create test scheduled entries.
3. Interpret given cron schedule expressions and answer lab questions.
- Complete cron‑related tasks; mark task done.

### Task 7 — Maintaining Your System: Package Management
Package managers handle installation, removal and updating software applications.

Debian / Ubuntu (`.deb`) family uses `apt`:
```bash
sudo apt update          # refresh package index cache
sudo apt install <pkg>   # install new package
sudo apt remove <pkg>    # remove package
sudo apt search <term>   # search available packages
```
> `sudo` = execute command with elevated root privileges.

> Security context: Compromised machines may have unwanted packages installed; package lists can be audited during incident‑response.

Lab workflow:
1. Run apt commands to search / query package information on VM.
2. Answer package‑management lab questions; mark task complete.

### Task 8 — Maintaining Your System: Logs
Linux keeps extensive log files, primarily stored under `/var/log`. Important log files:
- `/var/log/syslog`: General system‑wide log (Debian/Ubuntu)
- `/var/log/auth.log`: Authentication events — SSH logins, sudo usage (extremely valuable for IR investigations!)
- Application‑specific logs also stored under `/var/log/` subdirectories.

Tools for reading logs: `cat`, `less`, `head`, `tail`, `tail -f` for following live log stream, `grep` for filtering events.

> SOC / IR takeaway: `auth.log` is primary source for investigating successful / failed SSH logins and privilege elevation attempts.

Lab workflow:
1. Navigate to `/var/log`.
2. Inspect `syslog` and `auth.log` using `grep` / `tail`.
3. Filter logs to find specific events and answer lab questions.
- Complete log‑analysis questions; mark task finished.

### Task 9 — Conclusions & Summaries
- Recap of room topics:
  - Terminal editors `nano` (simple) and `vim` (powerful modal editor)
  - Text‑processing utilities: `wc`, `sort`, `cut`, `uniq`, `diff`, `tar` with pipe chaining
  - Process management: `ps aux`, `top`, `kill` / `kill‑9` for process termination
  - Cron job scheduling syntax and `crontab` utilities (common persistence technique)
  - APT package‑management workflow for Debian‑based systems
  - System logs in `/var/log`, critical `auth.log` for authentication auditing
- Reading‑only conclusion task; mark finished.

## What I Learned
- Terminal editors:
  - `nano`: beginner‑friendly; `Ctrl+O` save, `Ctrl+X` exit.
  - `vim`: modal editor, `i` insert mode, `Esc` normal mode, `:wq` save‑quit.
- Text‑processing utilities often used with pipe `|`:
  - `wc` count lines/characters; `sort` sort lines; `cut` extract fields; `uniq` deduplicate; `diff` compare files; `tar` create/extract compressed archives.
- Process management:
  - `ps aux` show all system‑wide processes with PID/user/resource stats; `top` live interactive monitor.
  - `kill <PID>` terminate process; `kill -9 <PID>` force kill hung process.
- Cron scheduling: five‑field time syntax, `crontab -e / -l / -r` commands. Cron is well‑known attacker persistence mechanism on Linux hosts.
- Debian/Ubuntu `apt` package manager: `update`, `install`, `remove`, `search` operations require `sudo` root elevation.
- System logs reside under `/var/log`. `auth.log` tracks login and sudo activity and is critical for incident‑response investigations.

## Challenges & Observations
> - Vim modal‑mode trips up new users; remember `Esc` to get back to normal mode.
> - Cron jobs are a high‑value persistence location; always check `crontab -l` and `/etc/cron.*` folders during IR.
> - `kill -9` force‑kill should be used only as last resort, it does not let process clean‑up gracefully.
> - `/var/log/auth.log` is first place to look for suspicious SSH logins and privilege escalation activity on Ubuntu/Debian systems.

## Useful Notes
> Linux Fundamentals Part 3 Cheat‑sheet
```bash
# Text editors
nano file.txt
vim file.txt

# Text‑processing utilities
wc -l file.txt
sort file.txt | uniq
cut -d':' -f1 /etc/passwd
diff file1.txt file2.txt
tar -zcvf archive.tar.gz myfolder/

# Process management
ps aux
top
kill <PID>
kill -9 <PID>

# Cron scheduling
crontab -e
crontab -l
crontab -r

# Apt package management (Ubuntu/Debian)
sudo apt update
sudo apt search keyword
sudo apt install package
sudo apt remove package

# Log inspection
cd /var/log
tail -f /var/log/auth.log
grep "sshd" /var/log/auth.log
```
> Crontab time format: `m h dom mon dow  command`

## Personal Takeaways
> This completes the Linux fundamentals trilogy. Many topics in this room are directly relevant for blue‑team incident‑response: inspecting running processes, auditing cron persistence, reviewing authentication logs in `auth.log`. Mastery of these tools is essential when investigating potentially compromised Linux machines.
