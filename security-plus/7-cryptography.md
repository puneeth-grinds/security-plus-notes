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

---

## 2. Encryption Algorithms

### Symmetric Algorithms

Use a **single shared key** — faster than asymmetric.

| Algorithm | Type | Key Size | Status |
|-----------|------|----------|--------|
| **AES** | Block | 128 / 192 / 256-bit | ✅ Current standard (replaced DES & 3DES) |
| **DES** | Block | 56-bit | ❌ Deprecated |
| **3DES** | Block | 168-bit (3×56) | ❌ Deprecated — stopgap that ran DES 3 times in a row |
| **Blowfish** | Block | 64-bit | ❌ Rarely used — was a free DES replacement |
| **Twofish** | Block | 128/192/256-bit | ❌ Lost to AES in the final selection |
| **RC4** | Stream | Variable | ❌ Broken — early stream cipher, no longer secure |

> 🔑 **Only AES matters for modern use.** Everything else is deprecated/broken. If the exam asks "current symmetric standard" → **AES**.

---

### Asymmetric Algorithms

#### RSA (Rivest, Shamir, Adleman)

- Most widely used asymmetric algorithm
- Based on **factoring two large prime numbers**
- Supports **1024–4096 bit** keys

#### ECC (Elliptic Curve Cryptography)

- **Same security as RSA but with much smaller key sizes** → more efficient
- Variants: **ECDSA** (digital signatures), **ECDH** (key exchange), **ECDHE** (ephemeral key exchange — used in TLS)

#### Diffie-Hellman (DH)

- **Key exchange algorithm** — lets two parties agree on a shared symmetric key over an untrusted network **without ever transmitting the key itself**
- **ECDHE** = Elliptic Curve Diffie-Hellman Ephemeral — creates a **new key for every session** (forward secrecy)

> 🔑 **Diffie-Hellman doesn't encrypt data** — it only establishes a shared key. The actual encryption happens with a symmetric algorithm like AES after the key is agreed on.

---

### Post-Quantum Cryptography

- A sufficiently powerful **quantum computer can break RSA, ECC, and DH** — all current asymmetric algorithms
- Post-quantum algorithms are being developed to resist quantum attacks
- NIST is standardizing new algorithms (e.g., CRYSTALS-Kyber, CRYSTALS-Dilithium)

> 🔑 **Quantum breaks asymmetric, not symmetric.** AES-256 is still considered quantum-resistant. The threat is to RSA/ECC/DH.

---

## 3. Encryption Levels

Encryption can be applied at different levels — from the entire disk down to individual fields.

| Level | What it encrypts | Key detail |
|-------|-----------------|------------|
| **Full-Disk (FDE)** | Every bit on the physical drive | **BitLocker** (Windows). Protects against **physical theft** when powered off. Weakness: once booted & unlocked, all authenticated users/processes see decrypted data. Does **not** protect against malware |
| **Partition** | Only a specific partition | Keeps OS partition unencrypted, encrypts sensitive data partition only |
| **Volume** | A logical container (can span multiple partitions or disks) | Protects everything inside that logical volume |
| **File-Level** | Individual files only | ✅ Granular control. ❌ Metadata (filenames, sizes, timestamps) remains visible |
| **Database-Level** | Entire database file, or specific tables/columns/rows | Applied broadly across database storage |
| **Record-Level** | Specific sensitive fields within a record | Rest of data stays plaintext. ✅ Even DB admins can't read without key. ❌ Key management overhead |

> 🔑 **FDE protects against physical theft, not malware.** Once the system is booted and unlocked, encryption is transparent — malware running as an authenticated process can read everything.

> 🔑 **More granular = more control but more key management.** Full-disk is simplest to manage; record-level gives most precision but hardest to maintain.

## 4. Hashing and Salting

- Hash is a oneway mathematical function that takes an input of any size and it produces a fixed length of output 

1. MD5
- Message Digest 5
- Provides 128 digest and now is broken 

2. SHA-1  - Secure Hash Algorithm 
- standard used for many years 
- 160 bit digest 
- Deprecated

3. SHA-2
- Family of SHA amilies and include sha-256, sha-384, sha-224 and sha-512
- mostly used - TLS

4. SHA-3
- Selected by NIST
- Backup for SHA-2

5. HAMC - hash based messaged authenticated code 
- Not a stadnalone and combines already exisiting algorithm 
- Provides authentication and integrity

Salting the hash 
- Salt is a unique password created before hash and is combines weith the password begfore it is. hashed 
- Salting is combined with slow hashing and also adds a factor  called pepper which will slow down the bruteforce attack and is called as key streching 
