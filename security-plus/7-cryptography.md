# DOMAIN 1 — Cryptography

> **Cryptography** = the practice and study of writing and solving codes to hide the meaning of information from anyone who is not supposed to see it.

> **Encryption** = the process of converting plain readable text into **ciphertext** using algorithms. Encryption protects data in **all 3 states** (at rest, in transit, in use).

---

## 1. Symmetric & Asymmetric Encryption

### Symmetric Encryption

Uses the **same key** for both encryption and decryption — also called a **private key** or **shared key**.

**How it works:** Plaintext undergoes mathematical operations — **substitution, permutations, and bitwise XOR** — to produce ciphertext. The decrypter runs the same operations **in reverse** with the same shared key.

| Algorithm | Details |
|-----------|---------|
| **AES (Advanced Encryption Standard)** | The modern standard — performs **10-14 rounds** of transformation depending on key size (128/192/256-bit) |
| **DES / 3DES** | Older standards — DES is deprecated, 3DES applies DES three times |

| Advantage | Disadvantage |
|-----------|-------------|
| **100 to 1,000x faster** than asymmetric algorithms — ideal for bulk data | **Key distribution problem** — both sides need the same key, and that key must be transferred safely |

---

### Asymmetric Encryption

Uses a **key pair** instead of a single key — also called **public key cryptography**.

| Key | Purpose |
|-----|---------|
| **Public key** | **Publicly distributed** — anyone can use it to encrypt data for you |
| **Private key** | **Kept secret** — only you have it, used to decrypt what the public key encrypted |

**Trapdoor function:** A mathematical function that is **easy to perform in one direction** but **extremely difficult to reverse** without special secret information (the private key).

| Algorithm | Details |
|-----------|---------|
| **RSA** | Based on the difficulty of factoring large prime numbers — most widely known |
| **ECC (Elliptic Curve Cryptography)** | Achieves same security as RSA with **smaller key sizes** — more efficient |

| Advantage | Disadvantage |
|-----------|-------------|
| **Solves key distribution** — public key can be shared openly | **Much slower** than symmetric — rarely used for bulk data encryption |
| **Non-repudiation** — digital signatures prove who sent it | Computationally expensive |

**Symmetric vs Asymmetric — Quick comparison:**

| | Symmetric | Asymmetric |
|--|-----------|-----------|
| **Keys** | 1 shared key | 2 keys (public + private) |
| **Speed** | ✅ Very fast | ❌ Slow |
| **Key distribution** | ❌ Problem — must share securely | ✅ Solved — public key is open |
| **Non-repudiation** | ❌ No | ✅ Yes (digital signatures) |
| **Best for** | Bulk data encryption | Key exchange, digital signatures |
| **Examples** | AES, DES, 3DES | RSA, ECC |

> 🔑 **In practice, both are used together:** Asymmetric encryption securely exchanges the symmetric key → then symmetric encryption handles the bulk data (this is how **TLS/HTTPS** works).

> 🔑 **Trapdoor function** = easy one way, hard to reverse. If the exam asks "what mathematical property underlies asymmetric encryption?" → **trapdoor function**.

> 🔑 **Non-repudiation = asymmetric only.** Symmetric can't provide non-repudiation because both parties share the same key — you can't prove which one sent the message.

---

### Hybrid Encryption

**Asymmetric for key exchange → Symmetric for bulk data.** Best of both worlds.

1. Asymmetric encryption securely sends the symmetric key
2. Symmetric encryption handles the actual data (fast)

> This is exactly how **TLS/HTTPS** works — asymmetric handshake, symmetric session.

> 🔑 **Exam asks "how does TLS/HTTPS secure data?"** → Hybrid encryption.

---

### Block Cipher vs Stream Cipher

Two methods of *how* an algorithm processes plaintext.

| Feature | Block Cipher | Stream Cipher |
|---------|-------------|---------------|
| **Encrypts** | Fixed-size blocks | One bit/byte at a time |
| **Padding** | Yes (final block) | No |
| **Keystream** | No | Yes (continuous, from key + IV) |
| **Speed** | Slower per unit | Faster for streaming |
| **Use case** | File/disk encryption | Real-time comms, video |
| **Example** | AES | RC4, ChaCha20 |

- Stream ciphers are almost always **symmetric**
- **AES** = block cipher (128-bit blocks)

> 🔑 **Exam shortcut:** See "padding" → block cipher. See "real-time" or "streaming" → stream cipher.

## 2. Encryption Algorithms 

1. Symmetric Algorithms 
- Use a single shared key and faster compared asymmetric 
- AES: Advanced Encryption Standard
- Itreplaces DES and 3DES and it supports 128 it, 192 bit and 256 bit 
- DES, 3DES, RC4, Twofish and blowfish are deprecated 
- DES is a blockcipher and 56 bit key
- 3DES is a created model to replace DES until the full replacesment for DES was discovered, and it uses DES but 3 times in a row
- Blowfish was a free replacement created for DES and iut weas 64-bit sized and rarelyu uses today 
- Twofish was the followup for Blowfsh and it was the finalist but AES won 
- RC4 was a stream cipger and was used early but now considered brokenm 

2. Asymmetric algorithms 
1. RSA 
- Rivest, Shamir and Adleman who were the creators 
- Most widely uses and it is fenerated by factoring of 2 large prime numbers 
- 1024-4096 bits is supported 

2. ECC
- Elliptic Cuver Cryptography
- Equivalent in. sercuyrity but much smaller sizes
- ECDSA(digital signaturte) ECDH ECDHE(TLS) are types of ECC

3. Diffie Hellman
- A key exchanhe algorithm that allows two parties to agree on a shared symmetric key over an untrusted network without ever transmitting the key itself
- ECDHE creates a key for every session 

4. Post Quantum Cryptogrpahy 
- A sufficient large quantum computer can break these keys 
