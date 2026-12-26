# TryHackMe: Hashing Basics
> Room URL: https://tryhackme.com/room/hashingbasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Cryptography‑Hashing‑Password‑Hashes‑Cracking‑File‑Integrity

## Room Goal
Third and final room of the cryptography series. Learn cryptographic hash functions, difference between hashing vs encryption, insecure vs secure password‑storage mechanisms, recognising common password hash formats, password cracking concepts, and using hashes for file integrity verification. Hands‑on deployable Linux VM for practical exercises. Critical knowledge for SOC analysts, incident responders and penetration testers.

## Prerequisites
- Completed **Cryptography Basics** and **Public Key Cryptography Basics**
- Understand core crypto security properties (confidentiality, integrity)
- Lab VM credentials:
  - Username: `user`
  - Password: `Tryhackme123!`
- Connect via in‑browser split‑screen or SSH `ssh user@MACHINE_IP`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Hashing is a core cryptographic primitive. Unlike encryption, hashing is **one‑way operation**. This room covers hash‑function properties, password storage practices, password cracking, and integrity checking.
> Three‑part cryptography series recap:
> 1. Cryptography Basics
> 2. Public Key Cryptography Basics
> 3. Hashing Basics (this room)
- Learning Objectives:
  - Understand cryptographic hash‑function core properties
  - Differentiate hashing vs encryption
  - Compare insecure plain‑text storage vs secure password‑hashing (salted hashes)
  - Recognise common password hash formats
  - Learn fundamentals of password cracking
  - Use hashes to verify file integrity
- Start lab VM; mark task finished.

### Task 2 — Hash Functions
Cryptographic hash function takes arbitrary‑length input data and produces fixed‑length digest (hash value).

#### Key Hash‑Function Properties
1. **One‑way / Irreversible**: You cannot recover original input only from the output hash digest. (Major difference from encryption; encryption can decrypt back to plaintext).
2. **Deterministic**: Same input **always produces exactly identical hash output**.
3. **Avalanche effect**: Tiny change to input results in completely different hash digest output.
4. **Collision‑resistance**: Finding two different inputs that produce identical hash should be computationally infeasible.

> ⚠️ Broken legacy hash algorithms: **MD5, SHA‑1** — collisions are practical; should no longer be used for security purposes.
> Modern secure hash algorithms: SHA‑256, SHA‑512.

> Distinction:
> - **Encryption**: Two‑way; encrypt → decrypt to get original data back.
> - **Hashing**: One‑way; cannot reverse digest back to source input.

Lab workflow:
1. On VM use command‑line tools (`md5sum`, `sha256sum`) to generate hash digests for sample files.
2. Observe avalanche effect: modify one character in input and compare resulting hash output.
- Answer hash‑function property knowledge‑check; mark task done.

### Task 3 — Insecure Password Storage for Authentication
Plain‑text password storage: saving user passwords exactly as typed in database/file.
- **Extremely insecure**: If database leaks, every user password is exposed directly.
- Even storing unsalted raw hashes is risky. Attackers can use pre‑computed **rainbow tables** to lookup hash values and recover original passwords quickly.

> Rainbow tables: large pre‑computed lookup table of plaintext‑to‑hash pairs for fast hash reversal attacks against unsalted hashes.
Lab workflow:
1. Inspect example insecure plain‑text and unsalted‑hash password storage files on lab VM.
- Answer insecure‑storage lab‑questions; mark task complete.

### Task 4 — Using Hashing for Secure Password Storage
**Salted password hashing**: Mitigate rainbow‑table attacks.
- **Salt**: Random unique string generated *per‑user*. Salt gets appended/prepended to user password before hashing.
- Each user gets different salt; identical passwords will produce completely different final hash values.
- Salt is stored alongside hash value; salt does **not** need to be kept secret.

Slow password‑hashing algorithms (key‑derivation functions): intentionally computationally expensive to slow down brute‑force cracking attempts:
- `bcrypt`, `Argon2`, `PBKDF2`.

> Workflow: `Password + Unique Salt → Slow hash function → Store hash + salt together`.
Lab workflow:
1. Examine salted hash examples on lab VM, compare effect of unique salts for identical passwords.
- Answer secure‑password‑storage concept‑check; mark task finished.

### Task 5 — Recognising Password Hashes
Different systems produce distinct hash formats. Each hash type has identifying markers / length characteristics. Common examples:
- MD5, SHA1, SHA256 (unsalted raw hashes)
- Linux `/etc/shadow` hashes: `$1$` for MD5‑based, `$2b$` for bcrypt
- Windows NTLM hash: 32‑character hex string.

> `/etc/shadow` file on Linux stores users’ salted password hashes, salts and metadata; regular users cannot read it, requires root privileges.
Lab workflow:
1. Inspect sample hash strings on VM, identify hash‑type markers.
- Answer hash‑recognition lab‑questions; mark task done.

### Task 6 — Password Cracking
Password‑cracking workflow:
1. Attacker obtains hash (e.g. stolen `/etc/shadow`, database dump leak).
2. Guess candidate password, compute its hash.
3. Compare computed hash against stolen target hash. If match found → guess is correct password.

Common cracking approaches:
1. **Dictionary attack**: Use wordlist of common passwords.
2. **Brute‑force attack**: Try every possible character combination (very slow for long passwords).
3. **Hybrid attack**: Modify dictionary words (add numbers/symbols).

> Slow hashing algorithms like bcrypt drastically increase time required for cracking attacks.
Lab workflow:
1. Use example hash‑cracking tool exercise on lab VM.
- Answer password‑cracking lab‑questions; mark task complete.

### Task 7 — Hashing for Integrity Checking
Hashes are used to verify **file integrity**: confirm file has not been modified, corrupted or tampered with.
1. Author publishes original file + its known good hash digest.
2. User downloads file, computes local hash of downloaded copy.
3. Compare locally‑computed hash against published reference hash value. If they match → file is identical to original.

> Important note: Hashing provides **integrity**, it does **not** provide confidentiality (does not encrypt data).
Tools: `md5sum`, `sha256sum` on Linux for generating and verifying file hashes.

Lab workflow:
1. Compute hash of sample file on VM.
2. Alter file content, recompute hash and observe digest changes.
3. Compare against reference hash value to validate integrity.
- Answer file‑integrity lab‑questions; mark task finished.

### Task 8 — Conclusion
Recap room topics:
- Hash‑functions: one‑way, deterministic, avalanche‑effect, collision‑resistance. Hashing ≠ encryption (cannot reverse digest). Avoid broken MD5 / SHA‑1.
- Password storage: Plain‑text and unsalted‑hashes are insecure; vulnerable to rainbow‑table attacks.
- Salted slow password hashing (bcrypt, Argon2, PBKDF2): per‑user random salt mitigates rainbow tables, computational cost slows cracking attempts. Salt stored with hash.
- Recognise hash formats; Linux `/etc/shadow` stores user password hashes.
- Password‑cracking methods: dictionary, brute‑force, hybrid attacks. Slow hashing raises attacker work‑factor.
- Use hashes for file integrity verification; does not offer confidentiality.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Cryptographic hash functions produce fixed‑length digest from arbitrary input; **one‑way operation, cannot reverse digest back to original input**. Deterministic output, avalanche effect, collision‑resistance are core properties.
- MD5 and SHA‑1 are cryptographically broken due to feasible collision attacks; use SHA‑256/SHA‑512 instead.
- Hashing ≠ Encryption: Encryption is reversible; hashing is irreversible.
- Password storage:
  - Plain‑text passwords are catastrophic if leaked.
  - Unsalted hashes are vulnerable to rainbow‑table pre‑computation attacks.
  - Salted password hashing: unique random salt for each user; store salt together with hash. Slow KDF algorithms like bcrypt increase difficulty for password‑cracking.
- Linux stores user password hashes inside `/etc/shadow` (requires root access). Hash prefix markers identify hash algorithm type (e.g `$2b$` = bcrypt).
- Password‑cracking techniques: dictionary‑attack, brute‑force, hybrid.
- Hashes are used for **file integrity checking**: compare computed hash against trusted reference hash to detect tampering or file corruption. Hashes provide integrity but **not confidentiality**.

## Challenges & Observations
> - Salt is not secret; you store salt alongside hash, secrecy is not required for salt to work against rainbow tables.
> - MD5 / SHA1 are fine for non‑security‑related checksums, but must **never** be used for passwords or security‑critical integrity.
> - Hashing only guarantees integrity, it does **not** encrypt data. If you need confidentiality you still require encryption.
> - Slow password hashing algorithms are intentionally computationally expensive — this is a security feature to slow password cracking.

## Useful Notes
> Hashing Basics Cheat‑Sheet
```bash
# Compute file hashes on Linux
md5sum filename
sha256sum filename
```

| Concept | Short Summary |
|---|---|
| Hash function | One‑way; arbitrary input → fixed‑length digest |
| Avalanche effect | Tiny input change → completely different hash output |
| Rainbow table | Pre‑computed lookup table for attacking unsalted hashes |
| Salt | Per‑user random string, added before hashing; stored with hash |
| /etc/shadow | Linux file holding user salted password‑hashes |
| Integrity check | Compare computed hash against trusted reference hash |

> Broken hashes: MD5, SHA‑1
> Recommended secure: SHA‑256, bcrypt, Argon2, PBKDF2

> Lab VM SSH credentials
- User: `user`
- Password: `Tryhackme123!`

## Personal Takeaways
> Hashing appears everywhere in cybersecurity: password storage, file integrity, digital signatures. Understanding salted hashes and why MD5/SHA‑1 are broken helps you evaluate security practices. As SOC / IR analyst you will encounter stolen password‑hashes, file‑hash IOCs for malware detection, and need to recognise unsafe password‑storage practices. This completes the full TryHackMe introductory cryptography trilogy.
