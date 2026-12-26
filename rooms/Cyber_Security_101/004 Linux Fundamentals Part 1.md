# TryHackMe: Linux Fundamentals Part 1
> Room URL: https://tryhackme.com/room/linuxfundamentalspart1
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Linux‑Basics‑CLI‑Navigation

## Room Goal
Absolute‑beginner Linux introduction. Learn core command‑line skills: connect to TryHackMe Linux VM via SSH, filesystem navigation (`pwd`, `ls`, `cd`), file & directory manipulation (`cat`, `touch`, `mkdir`, `cp`, `mv`, `rm`), file content viewing, wildcard globbing. Hands‑on deployable Linux VM; practice executing commands in a real Linux shell environment.

## Prerequisites
- No prior Linux command‑line knowledge required
- Deploy the target VM; connect over SSH using credentials provided inside room.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Linux is extremely common in cybersecurity, servers, cloud‑infrastructure and penetration‑testing environments. This room teaches the absolute essentials of working with the Linux command‑line shell.
- Learning Objectives:
  - Connect to remote Linux machine over SSH
  - Navigate the Linux filesystem structure
  - List, create, move, copy and delete files & directories
  - Read file contents from the terminal
  - Understand basic wildcard / glob pattern usage
- Start the deployable VM; note IP address and login credentials; mark task finished.

### Task 2 — Connecting to our Linux Machine (SSH)
**SSH (Secure Shell)**: Encrypted remote protocol to log‑into and interact with a remote Linux machine’s command‑line.

SSH connection syntax:
```bash
ssh username@MACHINE_IP
```
Lab workflow:
1. Open your local terminal / command prompt.
2. Use given username + VM IP address to establish SSH connection.
3. Accept host‑key fingerprint prompt, enter password when prompted.
4. You are now dropped into the remote Linux bash shell.
> Note: Password input will **not show any characters on screen** as you type (security feature).
- Answer connection‑related knowledge‑check; mark task done.

### Task 3 — Navigating the Filesystem
Key navigation commands:
1. `pwd` — **Print Working Directory**: Show what directory you are currently inside.
2. `ls` — **List**: Show files and folders inside current directory.
    - `ls -l` long detailed listing view (permissions, owner, size, timestamp)
    - `ls -a` show hidden files (filenames starting with `.`)
3. `cd` — **Change Directory**: move between folders
    - `cd /home` go to absolute path `/home`
    - `cd Documents` go into relative sub‑folder `Documents`
    - `cd ..` go **one directory level up** (parent directory)
    - `cd ~` jump straight to current user’s home folder

Filesystem structure note: Linux uses forward‑slash `/` as directory separator, root filesystem starts at `/`.
> Absolute path: starts from root `/`. Relative path: relative to where you currently are.

Lab workflow:
1. Use `pwd` to print current working directory.
2. Run `ls` / `ls -l` / `ls -a` to view directory contents.
3. Use `cd` to move around directories, use `cd ..` to go back‑up.
4. Answer path‑based investigative questions from VM filesystem.
- Complete navigation task questions; mark task complete.

### Task 4 — Working with Files
File‑interaction core commands:
1. `cat filename` — output / print file contents directly to terminal screen
2. `touch newfile.txt` — create a brand‑new empty file
3. `mkdir myfolder` — make / create a new directory (folder)
4. `cp source.txt destination.txt` — copy files; can also copy to directories
5. `mv oldname.txt newname.txt` — move OR rename files / directories
6. `rm unwanted.txt` — remove / delete files
    - `rm -r folder_name` recursively delete a directory and everything inside it

> ⚠️ Warning: `rm` deletes files permanently; there is no recycle‑bin/trash in the command‑line. Be especially careful with `rm -r`.

Lab workflow:
1. Create empty files with `touch`.
2. Create directories using `mkdir`.
3. Read file content with `cat`.
4. Copy files with `cp`, rename/move with `mv`.
5. Delete test files and folders with `rm` / `rm -r`.
6. Answer questions by reading content of target files on VM.
- Complete file‑manipulation lab questions; mark task finished.

### Task 5 — Wildcards
Wildcards (glob patterns) help select multiple files matching a pattern without typing every filename:
1. `*` — matches zero or more of any character
    - Example: `cat *.txt` → view every file ending with `.txt`
2. `?` — matches exactly one single character
    - Example: `cat file?.txt` matches `file1.txt`, `fileA.txt`

Examples:
```bash
ls *.log          # list all files ending with .log
rm note?.txt      # delete note1.txt, note2.txt etc
```
Lab workflow:
1. Practice listing files using `*` and `?` wildcards.
2. Use wildcards to read target group of files and answer task questions.
- Answer wildcard‑based questions; mark task done.

### Task 6 — Conclusion
- Recap core commands learned:
  - `ssh user@ip` remote connect
  - `pwd`, `ls`, `cd` filesystem navigation
  - `cat`, `touch`, `mkdir`, `cp`, `mv`, `rm` file/directory operations
  - `*` and `?` wildcard glob patterns for multi‑file selection
- Reading‑only conclusion task; mark finished.

## What I Learned
- SSH provides encrypted remote shell access to Linux machines; password input is silent (no echo to screen).
- Navigation:
  - `pwd` print current working directory
  - `ls [-l -a]` list directory contents; `-a` reveals dot‑prefixed hidden files
  - `cd` change directories; `cd ..` go up one parent directory; `cd ~` home directory shortcut
  - Absolute paths start with `/` (root), relative paths are relative to current location.
- File & directory operations:
  - `cat` read and print file contents to terminal
  - `touch` create empty file; `mkdir` create directory
  - `cp` copy; `mv` move or rename; `rm` delete files; `rm -r` delete directories recursively
  - Important warning: `rm` command has no recycle bin, deletions are permanent.
- Wildcard globbing:
  - `*` matches any sequence of characters
  - `?` matches exactly one character
  - Great for operating on groups of matching files at once.

## Challenges & Observations
> - Hidden files in Linux start with a leading dot `.`; only visible with `ls -a`.
> - When typing password over SSH you see nothing typed, this is normal security behaviour.
> - `rm -r` is destructive; double‑check your target before running recursive delete.
> - Wildcards save lots of repetitive typing when working with many similarly‑named files.

## Useful Notes
> Core Linux Part 1 command cheat‑sheet
```bash
# Remote connect
ssh username@MACHINE_IP

# Filesystem navigation
pwd
ls
ls -l
ls -a
cd target_dir
cd ..
cd ~

# File & directory work
cat file.txt
touch newfile
mkdir newfolder
cp source dest
mv old new
rm file
rm -r folder

# Wildcard examples
ls *.txt
cat file?.log
```

## Personal Takeaways
> These are the absolute foundational building blocks for all Linux‑based cybersecurity work. 
> Every other Linux‑focused room builds upon these simple navigation and file‑manipulation commands. 
> Getting comfortable on the bash command‑line is essential for SOC, offensive‑security and DFIR work.
