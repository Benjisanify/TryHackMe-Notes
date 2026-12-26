# TryHackMe: Cryptosystem
> Room URL: https://tryhackme.com/room/hfb1cryptosystem
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Crypto‑Challenge‑Weak‑RSA‑Factorization‑Exploit

## Room Goal
Short premium crypto challenge room. Exploit a **weak RSA implementation**: modulus `n` is generated using **two consecutive prime numbers**. Factor the RSA modulus mathematically, compute private exponent `d`, and decrypt the intercepted ciphertext to recover the secret flag. Requires basic Python and number‑theory understanding, builds upon prior public‑key cryptography knowledge. No VM; you solve locally on AttackBox with Python.

## Prerequisites
- Completed Cryptography trilogy: Cryptography Basics, Public Key Cryptography Basics, Hashing Basics
- Understand RSA mathematical workflow (`p`, `q`, `n`, `e`, `phi`, `d`)
- Python3 environment on AttackBox; need libraries like `gmpy2` / `sympy` for prime‑number operations

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Crypto Cryptosystem
- Room overview: Scenario — intercept encrypted communication between Cipher, Rivest, Shamir and Adleman. We capture RSA ciphertext `c`, public modulus `n`, public exponent `e`. Vulnerability: the primes `p` and `q` used to create modulus `n=p*q` are **consecutive primes** (`q` = next prime after `p`). This creates trivial factorization weakness.
- Learning Objectives:
  - Recognize insecure RSA key generation flaw (consecutive primes)
  - Factor weak RSA modulus `n` to recover original primes `p` and `q`
  - Compute Euler’s totient `phi(n) = (p‑1)*(q‑1)`
  - Calculate private decryption exponent `d` (modular inverse of `e` modulo phi)
  - Decrypt ciphertext using `pow(c, d, n)` and convert bytes to get flag

#### High‑level solving workflow
1. Given inputs: public modulus `n`, public exponent `e`, ciphertext `c`.
2. Since `q` is the next prime after `p`, start near integer square‑root of `n` and search for prime factor `p`. Compute `q = n // p`.
3. Compute totient: `phi = (p‑1)*(q‑1)`
4. Compute private exponent `d` = modular inverse of `e` modulo `phi`.
5. Decrypt ciphertext: `plain = pow(c, d, n)`
6. Convert integer plain value to bytes to read the secret flag.

Sample Python logic sketch:
```python
import gmpy2

n = ... # given modulus
e = ... # given public exponent
c = ... # intercepted ciphertext

p = gmpy2.isqrt(n)
while n % p != 0:
    p = gmpy2.next_prime(p)
q = n // p

phi = (p - 1) * (q - 1)
d = gmpy2.invert(e, phi)
decrypted_int = pow(c, d, n)

# convert integer to byte string for flag
from Crypto.Util.number import long_to_bytes
flag = long_to_bytes(decrypted_int)
print(flag.decode())
```
> Required packages install on AttackBox:
> `pip3 install gmpy2 pycryptodome`

Lab workflow:
1. Extract given challenge values `n`, `e`, `c` from room description.
2. Implement or adapt Python exploit code above.
3. Run script to factor modulus, compute private key and decrypt to retrieve flag.
4. Submit flag answer; mark task complete.

### Task 2 — Conclusion
- Recap key takeaway: RSA security depends heavily on secure prime‑number generation. Even large‑sized modulus becomes trivial to break if primes are chosen poorly (consecutive primes, small primes, reused primes). Secure RSA requires cryptographically‑strong, large, random non‑related primes.
- Reading‑only task.

## What I Learned
- RSA strength is **not only about modulus bit‑size**. Bad prime selection completely breaks security even for large‑bit n.
- When RSA primes `p` and `q` are consecutive primes, you can factor `n` quickly starting from integer square‑root of n.
- Full RSA math workflow: factor n → compute phi → compute modular inverse for d → `pow(c,d,n)` decrypt ciphertext integer → convert integer to bytes for plaintext/flag.
- Important libraries for crypto‑challenges: `gmpy2` for fast prime/modular‑arithmetic; `pycryptodome` for helper function `long_to_bytes()` converting big integers back to byte data.

## Challenges & Observations
> - The most obvious trap is forgetting to convert the decrypted integer value to bytes (`long_to_bytes`); printing raw integer will not give readable flag.
> - This flaw is real‑world risk; bad custom RSA implementations sometimes generate predictable primes.
> - `gmpy2` is not part of standard python library; you must explicitly install it on AttackBox/Kali.

## Useful Notes
> Cryptosystem Challenge Cheat‑Snippet
```python
# Install required libraries
# pip3 install gmpy2 pycryptodome

import gmpy2
from Crypto.Util.number import long_to_bytes

n = PUT_YOUR_N_VALUE
e = PUT_YOUR_E_VALUE
c = PUT_YOUR_C_VALUE

p = gmpy2.isqrt(n)
while n % p != 0:
    p = gmpy2.next_prime(p)
q = n // p

phi = (p - 1) * (q - 1)
d = gmpy2.invert(e, phi)
decrypted = pow(c, d, n)
flag = long_to_bytes(decrypted)
print(flag.decode())
```

## Personal Takeaways
> This small challenge demonstrates that cryptography security depends on implementation quality, not just the algorithm itself. Even proven secure algorithms like RSA can be completely compromised by poor key‑generation practices. This is a common theme seen in real‑world vulnerabilities and CTF crypto challenges.
