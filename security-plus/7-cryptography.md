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

Combines the best of both worlds — **asymmetric for key exchange, symmetric for bulk data**.

**How it works:**
1. Asymmetric encryption securely sends the symmetric key
2. Symmetric encryption handles the actual data (fast)

**Real-world example — Online Banking:**
1. Your browser and bank exchange keys using **asymmetric encryption** (RSA/ECC)
2. Once connected, all data transfers use **symmetric encryption** (AES) for speed

> This is exactly how **TLS/HTTPS** works — the handshake is asymmetric, the session is symmetric.

| Aspect | Role |
|--------|------|
| **Asymmetric** | Securely exchange the symmetric key |
| **Symmetric** | Encrypt the actual bulk data (fast) |

> 🔑 **If the exam asks "how does TLS work?" or "how does HTTPS secure data?"** → Hybrid encryption. Asymmetric for the handshake, symmetric for the session.

---

### Block Cipher vs Stream Cipher

These are two **methods** of encrypting data — they describe *how* the algorithm processes the plaintext.

#### Block Cipher

- Encrypts data in **fixed-size blocks** (e.g., 128-bit blocks)
- If the last block isn't full → **padding is added** to complete it
- **AES** is a block cipher

| Feature | Detail |
|---------|--------|
| **Unit** | Fixed-size blocks |
| **Padding** | Added at the final block if needed |
| **Example** | AES (128-bit blocks) |

#### Stream Cipher

- Encrypts **one bit or byte at a time**
- Uses a **continuous keystream** (generated from key + IV)
- Almost always **symmetric**
- Faster for real-time data (voice, video streaming)

| Feature | Detail |
|---------|--------|
| **Unit** | One bit/byte at a time |
| **Keystream** | Continuous, generated from key + IV |
| **Symmetric?** | Almost always yes |
| **Example** | RC4, ChaCha20 |

#### Block vs Stream — Quick Comparison

| Feature | Block Cipher | Stream Cipher |
|---------|-------------|---------------|
| **Encrypts** | Fixed-size blocks | One bit/byte at a time |
| **Padding** | Yes (final block) | No |
| **Speed** | Slower per unit | Faster for streaming |
| **Use case** | File encryption, disk encryption | Real-time comms, video streaming |
| **Example** | AES | RC4, ChaCha20 |

> 🔑 **Block vs Stream on the exam:** Block = chunks with padding. Stream = continuous flow, no padding. If you see "padding" in a question → block cipher. If you see "real-time" or "streaming" → stream cipher.