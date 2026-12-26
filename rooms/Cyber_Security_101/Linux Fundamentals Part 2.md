# TryHackMe: Linux Fundamentals Part 2
> Room URL: https://tryhackme.com/room/linuxfundamentalspart2
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Linux‑CLI‑Advanced‑Commands‑Permissions‑Filesystem

## Room Goal
Continue building Linux command‑line skills following **Linux Fundamentals Part 1**. Practice SSH remote access in depth, learn command arguments/flags, advanced file‑handling utilities (`find`, `grep`, `less`, `head`, `tail`), understand key standard Linux directory layout, and master core file permissions (users, groups, read‑write‑execute bits). Hands‑on deployable Linux VM for all practical exercises.

## Prerequisites
- Completed **Linux Fundamentals Part 1**
- Basic knowledge: `pwd`, `ls`, `cd`, `cat`, file/dir creation & deletion
- Deploy lab VM, connect via SSH with supplied credentials.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Build on Part 1 foundational CLI knowledge. Expand command‑line tooling, explore Linux filesystem layout, and learn the critical permission model that governs file access. These concepts are heavily used in both blue‑team and offensive cybersecurity work.
- Learning Objectives:
  - Reinforce remote SSH access to Linux VM
  - Work with command‑line arguments / flags
  - Use utilities: `grep`, `find`, `less`, `head`, `tail` for searching & viewing files
  - Understand purpose of common system directories on Linux
  - Learn Linux file permissions: users, groups, read‑write‑execute (`rwx`) bits
- Read intro; mark task finished.

### Task 2 — Start Your Machines
- Deploy the target Linux VM, wait for boot. Note machine IP address and default login credentials provided in room.
> Tip: You can connect via OpenSSH client in your local terminal or use TryHackMe’s in‑browser web terminal.
- Mark task complete.

### Task 3 — Accessing Linux Remotely
Reinforce SSH usage:
```bash
ssh username@MACHINE_IP
```
- Password input is silent; no characters echo while typing.
- You can specify alternate port with `-p`: `ssh username@MACHINE_IP -p 22`
- Basic troubleshooting tips: verify VM is fully booted, check IP, confirm correct username/password.
- Connect to VM over SSH, confirm shell access; answer knowledge‑check; mark task done.

### Task 4 — Extending Commands: Arguments
Commands accept **arguments** (targets) and **flags/options** (modify behaviour, prefixed with `-` or `--`).

Common example commands:
1. `ls -l` → `-l` flag enables long detailed listing
2. `ls -a` → `-a` shows hidden dot‑files
3. `ls -la` combine multiple short flags
4. `cat myfile.txt` — `myfile.txt` is the argument (target file to read)

#### Useful file‑viewing & searching utilities
| Command | Purpose |
|---|---|
| `less filename` | Pager tool; scroll through long files (arrow keys, `q` to quit) |
| `head filename` | Show first 10 lines of file; `head -n 5 filename` show top 5 lines |
| `tail filename` | Show last 10 lines of file; `tail -n 5 filename` show bottom 5 lines; `tail -f` follow live growing log file |
| `grep "pattern" file` | Search inside file for matching text pattern |
| `find /path -name "searchterm"` | Search filesystem for files/directories by name |

Example snippets:
```bash
head -n 10 /var/log/syslog
tail -f /var/log/syslog
grep "error" /var/log/syslog
find /home -name "*.txt"
```

Lab workflow:
1. Practice using flags and arguments on the VM.
2. Use `head` / `tail` / `less` to inspect long text files and logs.
3. Use `grep` to filter file content for specific search terms.
4. Use `find` to locate files across directory tree.
5. Answer investigative questions from VM files; mark task complete.

### Task 5 — Managing Files on Linux
Further file‑management practice combining tools from part 1 plus `find` / `grep`.
- Use `find` to locate files matching name patterns across different directories.
- Use `grep` to filter output of other commands via pipe `|` example:
```bash
ls -l /home | grep "thm"
```
> Pipe `|` sends output from first command as input into second command.
Lab workflow:
1. Locate target files with `find`.
2. Filter command output using pipe + `grep`.
3. Extract answers from discovered files; mark task finished.

### Task 6 — Common Directories
Overview of key standard Linux filesystem directories:

| Directory | Purpose |
|---|---|
| `/` | Root of entire filesystem, top‑level parent |
| `/home` | User home directories e.g `/home/thm` |
| `/root` | Home directory for root superuser account |
| `/etc` | System‑wide configuration files |
| `/var/log` | System and application log files (critical for IR / SOC work) |
| `/tmp` | Temporary files directory; contents cleared on reboot |
| `/bin` | Essential user binary executable programs |
| `/sbin` | System‑admin / root‑only binaries |
| `/usr` | User‑installed applications & documentation |

Lab workflow:
1. Navigate to these directories with `cd`, inspect contents with `ls`.
2. Answer directory‑purpose knowledge‑check questions; mark task done.

### Task 7 — Permissions: Users & Groups
Every file/directory has three permission sets:
1. **User (owner)** — permissions for file’s owner
2. **Group** — permissions for assigned user‑group members
3. **Other (everyone else)** — all other system users

Three permission bits:
- `r` = **Read** — view file / list directory contents
- `w` = **Write** — modify / delete file; create/remove files inside directory
- `x` = **Execute** — run file as program; enter/traverse a directory

View permissions with `ls -l`:
Example output snippet:
```
-rwxr-xr-- 1 thm users note.txt
```
Breakdown:
- `-` = regular file (`d` would mean directory)
- `rwx` → owner: read‑write‑execute
- `r‑x` → group: read + execute, no write
- `r‑‑` → other: only read

Users & groups commands:
- `whoami` — print current logged‑in username
- `groups` — show groups your current user belongs to

> Security relevance: Misconfigured file permissions are a very common Linux local‑privilege‑escalation vector in cybersecurity.
Lab workflow:
1. Run `ls -l` to inspect file permission strings on lab VM files.
2. Identify owner, group and rwx bits for given files.
3. Answer permission‑related investigative questions; mark task complete.

### Task 8 — Conclusion
- Recap key skills:
  - SSH remote access, command arguments and combining flags
  - Utilities: `less`, `head`, `tail`, `grep`, `find`, pipe `|`
  - Purpose of standard Linux system directories (`/etc`, `/var/log`, `/tmp`, `/home`, `/root` etc.)
  - File permission model: User‑Group‑Other with `rwx` read/write/execute bits; `ls‑l` view permissions
- Reading‑only conclusion task; mark finished.

## What I Learned
- Commands take arguments (target objects) and dash‑prefixed flags to change behaviour; multiple short flags can be combined.
- File utilities:
  - `less`: scrollable file viewer (`q` to quit)
  - `head` / `tail`: view start / end of files; `tail -f` follows live growing log files (very useful for log analysis)
  - `grep`: search for text patterns within files or piped input
  - `find`: search filesystem for files/directories by name
  - Pipe `|` redirect output of one command into another tool for filtering.
- Understand core Linux system directories: `/` root, `/home`, `/root`, `/etc` configs, `/var/log` logs, `/tmp` temp, `/bin`/`/sbin` binaries.
- Linux permission model: three classes (User‑Owner, Group, Other), three bits `r` read, `w` write, `x` execute. Directories require execute bit to be able to enter them. Misconfigured permissions are a key privilege‑escalation attack surface.
- `whoami` show current user; `groups` list groups for current user.

## Challenges & Observations
> - `tail -f` is indispensable when monitoring live log files for SOC incident‑response.
> - For directories the execute `x` bit controls ability to traverse/enter the folder, not running a program.
> - `/tmp` world‑writable temp directory, often abused by attackers to drop malware payloads.
> - Pipe `|` lets you chain commands together to filter large output without opening huge files in an editor.

## Useful Notes
> Linux Fundamentals Part 2 Cheat‑sheet
```bash
# SSH access
ssh username@MACHINE_IP

# File viewing & searching
less file.txt
head -n 5 file.txt
tail -n 5 file.txt
tail -f /var/log/syslog
grep "searchterm" file.txt
find /home -name "*.txt"

# Piping example
ls -l /home | grep thm

# Permissions inspection
ls -l
whoami
groups
```
> Important Directories
| Path | Function |
|---|---|
| `/` | Root filesystem |
| `/home` | Regular user home folders |
| `/root` | Root user home |
| `/etc` | Configuration files |
| `/var/log` | System logs |
| `/tmp` | Temporary files |

> Permission bits: `r` read, `w` write, `x` execute/traverse

## Personal Takeaways
> This room covers many day‑to‑day Linux skills used by SOC analysts doing log investigation and incident response. Being able to search files with `grep`, monitor live logs with `tail -f`, and interpret file permissions is critical for analysing compromised Linux hosts during IR work.
