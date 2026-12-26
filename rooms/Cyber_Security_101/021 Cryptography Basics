# TryHackMe: Cryptography Basics
> Room URL: https://tryhackme.com/room/cryptographybasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Cryptography‑Basics‑Symmetric‑Asymmetric‑XOR‑Modulo‑Caesar‑Cipher

## Room Goal
First room in the three‑part cryptography series. Introduce core cryptography terminology, historical ciphers (Caesar Cipher), symmetric and asymmetric encryption concepts, and foundational mathematical building‑blocks: XOR and modulo operations. No VM required; uses mental exercises and small Python examples. Critical background for understanding TLS, SSH, malware analysis and secure protocol operation in cybersecurity.

## Prerequisites
- Basic Linux command‑line familiarity (Pre‑Security path)
- No prior cryptography knowledge needed

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Cryptography enables secure communication even when adversaries are present. This is first of three‑part cryptography series:
  1. Cryptography Basics (this room)
  2. Public Key Cryptography Basics
  3. Hashing Basics
- Learning Objectives:
  - Learn core cryptography key‑terms and real‑world importance
  - Analyse historical Caesar cipher
  - Compare symmetric vs asymmetric encryption algorithms
  - Understand foundational math operations: XOR and modulo
- Read intro; mark task finished.

### Task 2 — Importance of Cryptography
Cryptography provides **confidentiality, integrity, authenticity** for data in‑transit and data‑at‑rest.

Real‑world use‑cases:
- Encrypt web / SSH session traffic so eavesdroppers cannot read credentials.
- Verify identity of remote servers (certificates for banking websites).
- Validate file integrity using hashing.

Important compliance standards:
- **PCI‑DSS**: Mandates encryption for credit‑card data (at rest and in transit).
- HIPAA / HITECH (USA): Healthcare records protection.
- GDPR (EU): General data‑protection regulation.

> Question answer: PCI DSS is the standard for handling credit‑card information.
- Answer knowledge‑check; mark task done.

### Task 3 — Plaintext to Ciphertext
Core cryptography terminology:
| Term | Definition |
|---|---|
| **Plaintext** | Original readable message / data before encryption |
| **Ciphertext** | Scrambled unreadable output after encryption |
| **Cipher** | Algorithm that transforms plaintext ↔ ciphertext |
| **Key** | Secret bit string used by cipher for encryption / decryption |
| **Encryption** | Plaintext → Ciphertext (using cipher + key) |
| **Decryption** | Ciphertext → Plaintext (using cipher + correct key) |

> Cipher algorithms are generally public; security relies on keeping the **key secret**, not keeping the algorithm secret.
- Answer lab definition‑questions; mark task complete.

### Task 4 — Historical Ciphers
**Caesar Cipher**: Simple shift cipher; shift each alphabet letter right (encrypt) / left (decrypt).
- English alphabet has 26 letters → only **25 unique possible keys**.
- Trivial to break via brute‑force: try all 25 shifts to find human‑readable plaintext.

Other historical ciphers mentioned:
- Vigenère cipher
- Enigma machine (WWII)
- One‑time pad (Cold‑War)

> You can use online tool like Cryptii to experiment with Caesar shift values.
- Solve Caesar cipher decryption challenge question; mark task finished.

### Task 5 — Types of Encryption
Two major encryption families: **Symmetric Encryption** and **Asymmetric Encryption (Public‑Key)**

#### Symmetric Encryption
> Same single secret key used for both encryption and decryption. Also called private‑key cryptography.
- Major challenge: Securely exchange the secret key between parties over untrusted channels.

Symmetric cipher examples:
1. **DES**: 56‑bit key. **Not secure today**, broken in under 24 hours (1999).
2. **3DES (Triple‑DES)**: Apply DES three times; deprecated 2019, avoid for new deployments.
3. **AES (Advanced Encryption Standard)**: Standard since 2001. Key sizes: 128 / 192 / 256‑bit. Industry‑standard modern symmetric cipher.

#### Asymmetric Encryption (Public‑Key Cryptography)
> Uses **key‑pair**: Public Key (can be shared openly) + Private Key (must be kept secret).
- Data encrypted with public key **can only be decrypted by matching private key**.
- Slower computational performance compared to symmetric ciphers.

Examples:
- RSA: Common, minimum recommended key‑size 2048‑bit.
- Diffie‑Hellman: **Key‑exchange protocol**, not direct‑encryption; establishes shared secret over insecure channel.
- ECC (Elliptic‑Curve Cryptography): Equivalent security with much shorter key‑length than RSA.

> Cryptography convention: Alice and Bob are placeholder names for two communicating parties.
- Answer knowledge‑check: DES is **Nay** not secure today; AES adopted in **2001**.
- Mark task done.

### Task 6 — Basic Math (XOR & Modulo)
#### XOR (Exclusive‑OR, symbol `^` / ⊕)
Binary bit‑wise operation:
| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Key XOR mathematical properties:
1. `A ⊕ A = 0`
2. `A ⊕ 0 = A`
3. Commutative: `A ⊕ B = B ⊕ A`
4. Associative: `(A⊕B)⊕C = A⊕(B⊕C)`

> Simple symmetric‑encryption concept: `Ciphertext = Plaintext XOR Key`; decrypt with `Ciphertext XOR Key = Plaintext`.
> You can test XOR inside Python3 interactive shell: `python3` → `0b1100 ^ 0b1010`.

#### Modulo Operation (`%`, mod)
> `X mod Y` = remainder after dividing X by Y. Result is always in range `0 … Y‑1`.
> Real‑world analogy: 12‑hour clock arithmetic wraps around using modulo 12.
> Important limitation: Modulo operation is **not reversible**. Multiple different input values can produce same remainder result.

Python can handle arbitrarily large integers for modulo calculations.
- Solve math‑exercise questions for XOR and modulo; mark task complete.

### Task 7 — Summary
- Recap:
  - Cryptography provides confidentiality, integrity, authenticity for data at‑rest and in‑transit; compliance standards like PCI‑DSS, HIPAA, GDPR.
  - Core terms: plaintext, ciphertext, cipher, key, encryption, decryption.
  - Historical Caesar shift cipher is trivial to brute‑force due to only 25 possible keys.
  - Symmetric encryption uses single shared secret key (AES modern standard; DES insecure, 3DES deprecated).
  - Asymmetric public‑key cryptography uses public/private key‑pairs (RSA, Diffie‑Hellman key‑exchange, ECC).
  - Foundational math: XOR bit‑wise operation; modulo remainder arithmetic.
- Reading‑only summary task; mark finished.

## What I Learned
- Cryptography goal: secure communication in presence of adversaries, covering confidentiality, integrity, authenticity. Regulatory compliance standards apply to payment and healthcare datasets.
- Fundamental vocabulary: plaintext (readable input), ciphertext (scrambled output), cipher algorithm, secret key, encryption / decryption. Algorithms are public; security depends on secret key.
- Caesar cipher historical shift cipher is cryptographically weak, brute‑force feasible with only 25 possible shifts.
- **Symmetric**: one shared secret key for encrypt/decrypt. AES‑128/192/256 modern standard. DES obsolete; 3DES deprecated. Biggest practical challenge: secure key distribution.
- **Asymmetric (public‑key)**: public‑key for encrypt, private‑key for decrypt. RSA, Diffie‑Hellman (key‑exchange), ECC. Slower computation than symmetric ciphers.
- Math primitives:
  - XOR bit‑operation: `A^A=0`, `A^0=A`. Used widely in many cryptographic algorithms.
  - Modulo `%` gives division remainder; result bounded 0 to divisor‑1; operation is non‑reversible. Python can compute big‑integer XOR and modulo.

## Challenges & Observations
> - Never rely on security‑through‑obscurity; assume cipher algorithm is known to attackers, only key should be secret.
> - Symmetric encryption’s hardest real‑world problem is safely getting shared secret key to the other party. Asymmetric cryptography solves key‑exchange problems.
> - Caesar cipher demonstrates how small‑key‑space algorithms can be completely broken with trivial brute‑force.
> - Modulo operation is not reversible — same remainder value can come from infinitely many starting numbers.

## Useful Notes
> Cryptography Basics Cheat‑Sheet
| Term | Short Summary |
|---|---|
| Plaintext | Original readable data before encryption |
| Ciphertext | Encrypted scrambled output |
| Symmetric | Single shared secret key (AES is modern standard) |
| Asymmetric | Public‑key / private‑key key‑pair (RSA / ECC) |
| Caesar Cipher | Historical shift cipher; only 25 keys, easily brute‑forced |

```python
# Test XOR & Modulo in Python3
python3
0b1100 ^ 0b1010
23 % 6
```

> Compliance references
- PCI‑DSS: Credit‑card data security
- HIPAA / HITECH: US healthcare records
- GDPR: EU general‑data‑protection‑regulation

## Personal Takeaways
> This room lays the critical foundational vocabulary and mathematical background required to understand TLS, SSH and other real‑world secure protocols. Symmetric and asymmetric encryption each have distinct strengths and weaknesses; real‑world systems often combine both approaches. Historical ciphers show why key‑space size matters for resisting brute‑force attacks.
