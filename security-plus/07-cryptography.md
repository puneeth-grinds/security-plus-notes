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

---

## 4. Hashing and Salting

A **hash** is a one-way mathematical function that takes input of any size and produces a **fixed-length output**. Cannot be reversed.

| Algorithm | Digest Size | Status |
|-----------|------------|--------|
| **MD5** (Message Digest 5) | 128-bit | ❌ Broken |
| **SHA-1** (Secure Hash Algorithm) | 160-bit | ❌ Deprecated |
| **SHA-2** (family: SHA-224, SHA-256, SHA-384, SHA-512) | 224–512-bit | ✅ Most widely used — used in TLS |
| **SHA-3** | Variable | ✅ Selected by NIST as backup for SHA-2 |

**HMAC** (Hash-based Message Authentication Code)
- Not a standalone algorithm — **combines a hash algorithm with a secret key**
- Provides both **authentication** and **integrity**

### Salting the Hash

- A **salt** is a unique random value added to the password **before** it is hashed
- Prevents **rainbow table attacks** (precomputed hash lookups)
- Same password + different salt = different hash → attackers can't match hashes across users

> 🔑 **MD5 and SHA-1 are broken/deprecated.** If the exam asks "which hash is current?" → **SHA-2** (SHA-256 most common). SHA-3 is the backup.

**Key Stretching** = salt + slow hashing + **pepper** (secret value stored separately) — deliberately slows down brute-force attacks.

> 🔑 **Salt prevents rainbow tables.** Without salt, identical passwords produce identical hashes — easy to crack in bulk. **Salt** = unique per user, stored with hash. **Pepper** = secret, stored separately.

---

## 5. Public Key Infrastructure (PKI)

The **framework** that makes large-scale asymmetric cryptography possible across the internet. Public key cryptography = the algorithms; **PKI = the framework, policies, and management** around them.

### Certificate Authority (CA)

- **Digitally signs every public key it issues**
- Allows anyone receiving the key to **verify it's authentic**

### Key Escrow

- Storing a copy of a key with a **trusted third party** so it can be recovered if the organization loses it

### Public vs Private PKI

| Type | Used by | Detail |
|------|---------|--------|
| **Public PKI** | The internet at large | CAs like DigiCert, Let's Encrypt — browsers trust them by default |
| **Private PKI** | Enterprises internally | Organization runs its own CA for internal certificates |

**PKI provides:** Confidentiality, Authentication, Integrity, and Non-repudiation.

> 🔑 **PKI ≠ public key cryptography.** PKI is the trust framework (CAs, certificates, policies). Public key crypto is just the math (RSA, ECC).

> 🔑 **CA = the trust anchor.** If the exam asks "who validates a digital certificate?" → the **Certificate Authority**.

---

## 6. Certificate Authorities (CA)

CAs **issue, manage, and revoke digital certificates** — they vouch that someone is who they claim to be.

### Certificate Chain (Chain of Trust)

| Level | Role |
|-------|------|
| **Root CA** | Top of the chain — **signs its own certificate** (self-signed) |
| **Intermediate CA** | Signed by the Root CA — issues certificates on its behalf |
| **End-Entity Certificate** | Signed by an Intermediate CA — the cert your server/user actually uses |

### Public vs Private CAs

| Type | Example | Trust |
|------|---------|-------|
| **Public CA** | DigiCert, GoDaddy, Let's Encrypt | Trusted by any browser/OS by default |
| **Private CA** | Enterprise-run internal PKI | Only trusted within the organization |

> 🔑 **CA compromise is catastrophic** — if a Root CA is compromised, every certificate it ever issued is untrustworthy. This is why Root CAs are kept offline.

> 🔑 **Chain of trust on the exam:** Root CA → Intermediate CA → End-Entity Certificate. The Root signs the Intermediate, the Intermediate signs the end cert.

---

## 7. Digital Certificates

A digital certificate contains: **public key + owner info + CA's digital signature**. Follows the **X.509** standard (published by ITU — defines the exact fields in a certificate).

| Type | Detail |
|------|--------|
| **Self-signed** | Subject and issuer are the same. Free & quick, but **not trusted** by browsers/OS |
| **Third-party** | Issued by a recognized public CA — **trusted** by browsers/OS |
| **Wildcard** | Covers a domain + all subdomains: `*.example.com` → www, mail, api, etc. Risk: if private key is compromised, attacker can impersonate **all** subdomains |
| **SAN (Subject Alternative Name)** | Lists **multiple specific hostnames** in a single certificate |
| **Code signing** | Digitally signs software so users can confirm it **hasn't been tampered with** |
| **Client certificate** | Installed on a user's device — authenticates the **user to a server** |
| **Server certificate** | Identifies the **server to the client** — used during TLS handshake |

> 🔑 **Wildcard vs SAN:** Wildcard = `*.domain.com` (all subdomains). SAN = specific listed hostnames (can be completely different domains).

> 🔑 **X.509** = the standard for digital certificates. If the exam asks "what standard defines certificate format?" → X.509.

- Common file extensions: **.cer / .crt** = certificates in PEM-encoded format

---

## 8. Certificate Lifecycle

### 1. Request

- **CSR (Certificate Signing Request)** — entity sends this to the CA
- Contains: public key, common name, organization, country
- **Private key is generated at the same time but never sent to the CA**

### 2. Issuance

- CA validates the details and **signs the cert with the CA's own private key**
- Includes: key extensions, expiry date, etc.

### 3. Distribution & Use

- Certificate is used in TLS handshakes, signed emails, etc.
- **Private key must be kept safe** — if exposed, the cert must be revoked

### 4. Revocation

Two methods to check if a certificate has been revoked:

| Method | How it works |
|--------|-------------|
| **CRL (Certificate Revocation List)** | List of revoked cert serial numbers, digitally signed by the CA. Clients **periodically download** the full list |
| **OCSP (Online Certificate Status Protocol)** | Client sends a **real-time query** about a specific cert → OCSP responder checks and responds |

> 🔑 **CSR contains the public key, never the private key.** If the exam asks "what does a CSR include?" → public key + identity info. Private key stays with the requestor.

> 🔑 **CRL vs OCSP:** CRL = download the whole list (can be stale). OCSP = real-time check for one cert (faster, more current).

---

## 9. Digital Signatures

Proves three things: **Authenticity, Non-repudiation, and Integrity.** Does **NOT** provide confidentiality.

Combines **hashing + asymmetric encryption**.

**How it works:**

| Step | Sender | Receiver |
|------|--------|----------|
| 1 | Runs document through a **hash algorithm** → produces hash digest | Runs the received document through the **same hash algorithm** → produces their own hash digest |
| 2 | **Encrypts the hash with their private key** → digital signature | **Decrypts the signature with sender's public key** → recovers the original hash |
| 3 | Sends document + digital signature | **Compares both hashes** — if they match → integrity confirmed + sender verified |

> 🔑 **Digital signature ≠ confidentiality.** It proves who sent it (authenticity), that they can't deny it (non-repudiation), and that it wasn't altered (integrity). It does NOT hide the content.

> 🔑 **Sender signs with private key, receiver verifies with public key.** Don't confuse with encryption (encrypt with public, decrypt with private).

---

## 10. Key Management

No matter how strong the algorithm — it all comes down to how well the keys are managed.

### Key Length

- Longer key = harder to break (each additional bit **doubles** the keyspace)

| Type | Minimum | More Secure |
|------|---------|-------------|
| **Symmetric** | 128-bit | 256-bit |
| **Asymmetric (RSA)** | 2048-bit | 3072 / 4096-bit |
| **ECC** | 256-bit | 384-bit |

- **256-bit ECC ≈ 3072-bit RSA** in security (same protection, much smaller key)

### Key Exchange

How two parties share a cryptographic key before communicating.

| Method | How it works |
|--------|-------------|
| **Diffie-Hellman** | Two parties agree on a shared secret **without ever transmitting the key**. DHE = new key every session (forward secrecy) |
| **RSA Key Exchange** | Client generates a random symmetric session key → encrypts it with the server's **public key** from TLS cert → sends it to the server |

> 🔑 **DH vs RSA key exchange:** DH = both sides compute the key (never sent). RSA = client sends the key encrypted. DH with ephemeral keys (DHE/ECDHE) provides **forward secrecy** — RSA key exchange does not.

---

## 11. Transport Encryption

Technologies that secure **data in transit**.

| Protocol | What it does | Key detail |
|----------|-------------|------------|
| **TLS** (Transport Layer Security) | Puts the **S in HTTPS** — secures web traffic | Asymmetric handshake → symmetric bulk encryption |
| **SSH** (Secure Shell) | Remote login & command execution over untrusted networks | Port **22** |
| **IPsec** (Internet Protocol Security) | Encrypts at the **network layer** — entire IP packets, transparent to apps above | See below |
| **S/MIME** | **Email-level** encryption | Secures email content end-to-end |

### IPsec Components

| Component | Provides |
|-----------|----------|
| **AH** (Authentication Header) | Integrity + Authentication. ❌ No confidentiality |
| **ESP** (Encapsulating Security Payload) | ✅ Confidentiality + Integrity + Authentication |
| **IKE** (Internet Key Exchange) | Handles key negotiation |

### IPsec Modes

| Mode | What's encrypted |
|------|-----------------|
| **Transport** | Only the **payload** of the IP packet |
| **Tunnel** | Entire IP packet — wrapped inside a **new IP packet** |

### Port Numbers

| Protocol | Port |
|----------|------|
| **HTTPS (TLS)** | 443 |
| **SSH** | 22 |
| **IPsec ESP** | 50 |
| **IPsec AH** | 51 |
| **IKE** | 500 |

> 🔑 **AH vs ESP:** AH = no encryption (integrity/auth only). ESP = the full package (confidentiality + integrity + auth). If the exam asks "which IPsec protocol provides confidentiality?" → **ESP**.

> 🔑 **Transport vs Tunnel mode:** Transport = payload only (host-to-host). Tunnel = entire packet wrapped (used in VPNs).

- **TLS 1.3** is the current preferred version

---

## 12. Cryptographic Tools

Hardware and software tools that **protect cryptographic keys** and accelerate crypto operations.

| Tool | What it is |
|------|-----------|
| **TPM (Trusted Platform Module)** | Crypto chip **soldered to the motherboard**. Performs crypto operations and stores keys — keys **never leave the chip in plaintext** |
| **HSM (Hardware Security Module)** | **Enterprise-scale TPM** — dedicated hardware appliance for key management and crypto operations |
| **KMS (Key Management Service)** | Often cloud-based — **centralized service** that manages the entire lifecycle of cryptographic keys for an org |
| **Secure Enclave** | Isolated coprocessor / trusted execution environment built into the **system-on-chip** (e.g., Apple's Secure Enclave) |

> 🔑 **TPM = device-level, HSM = enterprise-level.** Both store keys in hardware. TPM is on the motherboard; HSM is a dedicated appliance.

> 🔑 **KMS** = manages key lifecycle (creation, rotation, revocation, destruction) centrally. Think AWS KMS, Azure Key Vault.

---

## 13. Obfuscation

Technique used to **hide the existence or meaning of sensitive data** so analysis becomes difficult. Goal: **slow down the attacker**, not stop them entirely.

### Steganography

- Hiding secret data inside an **ordinary carrier file** (image, audio, video) so the hidden data's **very existence is concealed**
- Can be combined with **cryptography** — encrypt the data first, then hide it

### Code Obfuscation

Transforming source code or compiled code to make it **harder for humans or automated tools to understand**.

| Technique | What it does |
|-----------|-------------|
| **Identifier Renaming** | Replaces meaningful variable/function names with **nonsensical ones** |
| **String Encryption** | Encrypts sensitive strings (API keys, URLs) in the binary — decrypted only at runtime |
| **Control Flow Flattening** | Rearranges natural code structure into a **complicated state machine** that's harder to follow |
| **Dead Code Insertion** | Adds **useless code** to mislead anyone reading/analyzing the program |
| **Anti-Debugging Tricks** | Detects when the program is running under a **debugger** and refuses to behave normally |

> 🔑 **Steganography hides that a message exists.** Encryption hides the message's meaning. They can be combined.

> 🔑 **Code obfuscation ≠ encryption.** It makes code harder to read but doesn't make it unbreakable — it **slows down** reverse engineering.

# Salting vs Key Stretching

| | Salting | Key stretching |
|---|---|---|
| **What it does** | Adds a **unique random value** to each password before hashing | Makes the hash **deliberately slow** by repeating it thousands of times |
| **Stops** | **Rainbow tables** and **identical hashes for identical passwords** | **Brute force and dictionary attacks** (billions of guesses per second) |
| **Tools** | Any hash plus a salt | **bcrypt, PBKDF2, scrypt, Argon2** |

## How to spot each one in a question

- **"Two users have the same password but different hashes"** or **"precomputed tables are useless"**: salting.
- **"Attacker guesses very fast on a stolen hash file"** or **"slow down each guess"**: key stretching.

🔑 Use both together. Salting makes every hash unique, and stretching makes every guess expensive.
