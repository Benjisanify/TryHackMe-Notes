# TryHackMe: Public Key Cryptography Basics
> Room URL: https://tryhackme.com/room/publickeycrypto
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Cryptography‑Asymmetric‑RSA‑Diffie‑Hellman‑SSH‑TLS‑PGP‑GPG

## Room Goal
Second room in the cryptography three‑part series. Dive deep into **asymmetric (public‑key) cryptography**. Learn RSA, Diffie‑Hellman key‑exchange, how SSH uses public‑keys, digital signatures / TLS certificates, plus PGP/GPG email encryption. Hands‑on deployable Linux VM for practical exercises. Understand how asymmetric cryptography solves authentication, authenticity, integrity and confidentiality for real‑world internet applications.

## Prerequisites
- Completed **Cryptography Basics** (symmetric crypto, XOR, modulo)
- Understand core crypto properties: Confidentiality, Authentication, Authenticity, Integrity
- Lab VM credentials:
  - Username: `user`
  - Password: `Tryhackme123!`
- Connect via in‑browser split‑screen or SSH `ssh user@MACHINE_IP`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Symmetric encryption primarily delivers **confidentiality**. Asymmetric / public‑key cryptography solves additional critical security goals: **authentication, authenticity, integrity**, alongside confidentiality.
Four core security pillars defined:
1. **Confidentiality**: Only authorised parties read data.
2. **Authentication**: Confirm identity of the communicating remote party.
3. **Authenticity**: Prove message originates from the claimed sender.
4. **Integrity**: Guarantee data was not altered / tampered in‑transit.

> This is second of three cryptography rooms:
> 1. Cryptography Basics
> 2. Public Key Cryptography Basics (this room)
> 3. Hashing Basics
- Learning Objectives:
  - Understand real‑world use‑cases for asymmetric cryptography
  - Learn RSA encryption / decryption fundamentals
  - Diffie‑Hellman secure key‑exchange over untrusted network
  - How SSH leverages public‑key cryptography
  - Digital signatures and SSL/TLS certificates
  - PGP / GPG for email file encryption & signing
- Start lab VM; mark task finished.

### Task 2 — Common Use of Asymmetric Encryption
Asymmetric cryptography two primary high‑level use‑cases:
1. **Encrypt data**: Encrypt with recipient’s **public key**; only matching private key can decrypt. Used to send confidential data to someone without pre‑shared secret.
2. **Digital Signatures**: Sign data with your **private key**. Anyone can verify signature using your public key. Provides **authenticity + integrity + non‑repudiation**.

> Important distinction:
> - Encrypt: Public‑key encrypt → Private‑key decrypt
> - Sign: Private‑key sign → Public‑key verify signature

Real‑world applications: SSH key auth, HTTPS/TLS certificates, PGP/GPG email signing‑encryption, code‑signing software packages.
- Answer concept knowledge‑check questions; mark task done.

### Task 3 — RSA
**RSA**: Most widely‑used asymmetric encryption algorithm. Relies on mathematical difficulty of large‑integer prime factorization.

RSA key‑pair generation high‑level steps:
1. Pick two large secret prime numbers `p` and `q`
2. Compute modulus `n = p * q`
3. Generate public exponent `e` and private exponent `d`
4. **Public key = (e, n)** — can be distributed openly
5. **Private key = (d, n)** — must be kept strictly secret

Mathematical operations:
- Encrypt: `ciphertext = plaintext^e mod n`
- Decrypt: `plaintext = ciphertext^d mod n`

> Limitation: RSA is **slow for large files**. In real‑life RSA almost never encrypts big payloads directly. Instead RSA encrypts a short *temporary symmetric session key*, then fast AES symmetric encryption handles the actual large data payload (hybrid cryptosystem).

Lab workflow:
1. On lab VM experiment with RSA key generation / encryption / decryption operations.
2. Observe hybrid crypto workflow: RSA wraps AES session key.
- Answer RSA lab‑questions; mark task complete.

### Task 4 — Diffie‑Hellman Key Exchange
**Diffie‑Hellman (DH)**: Not an encryption algorithm; it is a **secure key‑exchange protocol**.
- Two parties exchange public values over completely untrusted eavesdroppable network.
- Both sides independently compute identical shared secret value.
- Eavesdroppers observing all transmitted public data cannot calculate the final shared secret.
- Resulting shared secret is then used as key for fast symmetric encryption (AES).

> Common variants: Ephemeral Diffie‑Hellman (DHE) / Elliptic‑Curve Diffie‑Hellman (ECDHE) used inside TLS for forward‑secrecy.
Lab workflow:
1. Walk through DH exchange logic on lab VM exercises.
- Answer Diffie‑Hellman concept‑check; mark task finished.

### Task 5 — SSH
SSH uses public‑key cryptography for two purposes:
1. **Server authentication**: Client verifies identity of SSH server via server’s host‑key (prevents man‑in‑the‑middle attacks). First‑connect prompt asks you to accept host‑key fingerprint.
2. **Public‑key user authentication**: User generates private‑/public key‑pair (`ssh‑keygen`). Public key is placed on server inside `~/.ssh/authorized_keys`. User authenticates with private‑key instead of password.

SSH key‑pair workflow:
```bash
# Generate user key‑pair on client
ssh-keygen
# Copy public‑key to remote server
ssh-copy-id user@MACHINE_IP
# Now login without password
ssh user@MACHINE_IP
```
> Security note: Protect your private key file; never share private‑key. Public‑key can be freely distributed.
Lab workflow:
1. Generate SSH key‑pair on lab VM with `ssh‑keygen`.
2. Practice public‑key authentication workflow.
- Answer SSH lab‑questions; mark task done.

### Task 6 — Digital Signatures and Certificates
**Digital Signatures**: Created using signer’s private key. Anyone verifies using corresponding public key. Guarantees:
- Authenticity: message comes from claimed sender
- Integrity: message was not modified
- Non‑repudiation: sender cannot deny they signed it

**TLS / SSL Certificates**: Solve the big public‑key problem: *how do I trust that this public key truly belongs to the claimed entity?*
- Certificate Authority (CA) digitally signs entity’s public‑key inside X.509 certificate.
- Browsers / operating‑systems ship trusted root‑CA certificates.
- When you visit HTTPS website: server presents its CA‑signed certificate. Client validates CA signature to trust website’s public‑key.

> Without certificates public‑keys are vulnerable to MITM attacks. Certificates establish trust anchor.
Lab workflow: Inspect example certificate files on lab VM.
- Answer signature & certificate knowledge‑check; mark task complete.

### Task 7 — PGP and GPG
**PGP (Pretty Good Privacy)**: Standard for email / file encryption and signing.
**GPG (GNU Privacy Guard)**: Open‑source free implementation of the PGP standard.

Two main operations in GPG:
1. **Encrypt**: Use recipient’s public key; only their private‑key decrypts the data (confidentiality).
2. **Sign**: Sign with your own private‑key; others verify signature using your public‑key (authenticity + integrity).

Hybrid crypto under‑hood: GPG uses asymmetric crypto to wrap symmetric session key; symmetric cipher encrypts actual file / email content.

GPG key commands:
```bash
# Generate new GPG key‑pair
gpg --gen-key

# Encrypt file for target recipient
gpg -e -r recipient_name file.txt

# Sign a file
gpg -s file.txt

# Decrypt file
gpg -d encrypted_file.gpg
```
Lab workflow:
1. Generate GPG keys on lab VM.
2. Perform file encryption, signing, decryption exercises.
- Answer GPG investigative lab‑questions; mark task finished.

### Task 8 — Conclusion
Recap room topics:
- Four security pillars: Confidentiality, Authentication, Authenticity, Integrity.
- Asymmetric crypto two main operations: encrypt with public‑key; sign with private‑key.
- RSA: prime‑factorization based asymmetric algorithm; real‑world uses hybrid crypto (RSA encrypts short AES session‑key).
- Diffie‑Hellman: key‑exchange protocol, parties compute shared secret over untrusted network.
- SSH: host‑key for server authentication; user public‑key authentication (`ssh‑keygen`, `authorized_keys`).
- Digital signatures provide authenticity, integrity, non‑repudiation. CA‑signed TLS certificates solve public‑key trust problem for HTTPS.
- PGP/GPG: open‑source for email/file encryption & digital signing.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Four core cryptographic security goals: **Confidentiality, Authentication, Authenticity, Integrity**. Symmetric crypto mostly gives confidentiality; asymmetric adds authentication, authenticity, integrity.
- Asymmetric crypto two primary operations:
  - Encrypt: public‑key encrypt, private‑key decrypt (confidentiality to recipient).
  - Sign: private‑key sign, public‑key verify (authenticity, integrity, non‑repudiation).
- RSA relies on difficulty of large prime factorization. RSA is slow for large payloads; hybrid cryptography encrypts a short symmetric session key, bulk data encrypted with AES.
- Diffie‑Hellman is a **key‑exchange protocol**, not encryption. Parties derive identical shared secret over eavesdroppable network; secret feeds into symmetric cipher. ECDHE variant used in modern TLS.
- SSH public‑key auth: `ssh‑keygen` creates key‑pair; public key stored in `authorized_keys` on server. Server host‑key fingerprint prevents MITM attacks.
- Digital signatures prove origin and data has not been tampered. TLS X.509 certificates use trusted CA signatures to solve public‑key trust problem for HTTPS websites.
- GPG/PGP open‑source tooling for file and email encryption + signing, also uses hybrid crypto design.

## Challenges & Observations
> - Do not confuse Diffie‑Hellman (key‑exchange) with encryption algorithms like RSA; DH does not encrypt actual application data.
> - RSA is never used to encrypt huge files directly in production — always hybrid: RSA wraps AES session‑key.
> - SSH host‑key fingerprint warning on first‑connect is critical security check; ignore it and you are vulnerable to MITM.
> - Certificates solve the “trust” problem; without CA certificates there is no built‑in way to confirm a public‑key belongs to who it claims.

## Useful Notes
> Public‑Key Cryptography Cheat‑Sheet
```bash
# SSH key‑pair generation
ssh-keygen
ssh-copy-id user@MACHINE_IP

# GPG commands
gpg --gen-key
gpg -e -r recipient file.txt
gpg -s file.txt
gpg -d encrypted.gpg
```
> Core Asymmetric Operations
- Encrypt: Public‑key → encrypt | Private‑key → decrypt
- Sign: Private‑key → sign | Public‑key → verify signature

> Lab VM SSH credentials
- User: `user`
- Password: `Tryhackme123!`

## Personal Takeaways
> Public‑key cryptography is the backbone of modern internet security (HTTPS, SSH, secure email). Understanding hybrid cryptography is critical — asymmetric algorithms are computationally expensive so they are almost always paired with fast symmetric ciphers like AES. Certificates and trust‑anchors are required because public‑keys on their own provide no proof of ownership.
