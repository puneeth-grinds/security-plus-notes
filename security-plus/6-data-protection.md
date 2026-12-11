# DOMAIN 2 — Data Protection

---

## 1. Data Types

Data is classified along two dimensions:

| Dimension | What it means |
|-----------|--------------|
| **Technical structure** | How data is **organized inside the system** — its format and schema |
| **Regulatory category** | What **kind of information** it represents and **which laws apply** to it |

**Technical structure:**

| Type | Description | Security implication |
|------|-------------|---------------------|
| **Structured data** | Organized in a **defined schema** (databases, spreadsheets, SQL tables) | **Easy to search and easy to protect** — you know exactly where it is and what it contains |
| **Unstructured data** | Does **not follow a pre-defined schema** — documents, emails, images, videos, mixed data types | **Hard to protect** — scattered across systems, difficult to classify and monitor |

**Regulatory categories of protected data:**

| Category | What it covers | Key regulation |
|----------|---------------|----------------|
| **PHI (Protected Health Information)** | Medical conditions, treatments, prescriptions, health records | **HIPAA** |
| **PII (Personally Identifiable Information)** | Any data that can **identify an individual** — name, SSN, email, address, DOB | Various (GDPR, state privacy laws) |
| **Financial data** | Bank accounts, card numbers, transaction history, any financial records | **PCI-DSS** (cards) and **GLBA** (financial institutions) |
| **Child / Minor data** | Data collected from children | **COPPA** — applies to children **under age 13** |
| **Intellectual Property (IP)** | Patents, blueprints, source code, trade secrets, proprietary designs | Trade secret laws, NDAs, copyright |
| **Legal data** | Contracts, court filings, settlement agreements, justice-related documents | Attorney-client privilege, court rules |

> 🔑 **HIPAA = health data (PHI). PCI-DSS = payment card data. GLBA = financial institutions. COPPA = children under 13.** The exam tests which regulation matches which data type.

> 🔑 **Structured = easy to protect. Unstructured = hard to protect.** If the exam asks "which data type is most difficult to classify and secure?" → **unstructured data**.

> 🔑 **PII is the broadest category** — it can overlap with PHI (a patient's name + diagnosis), financial data (name + account number), and child data. If data can identify a person, it's PII regardless of what else it is.

---

## 2. Data Classification

A **label applied to data** that tells everyone in the organization how critical it is and how it should be handled.

**Key roles:**

| Role | Responsibility |
|------|---------------|
| **Data owner** | The **business person** who picks the classification — they understand the criticality of the data (NOT the IT team) |
| **Data custodian** | The **IT team** that provides the technical protection the classification requires (encryption, access controls, backups) |

> Data owner decides the label → Data custodian enforces the protection.

**Commercial / Business classification (lowest → highest):**

| Level | Description | Example |
|-------|-------------|---------|
| **Public** | Available to anyone, no restrictions — but still needs **integrity protection** (not confidentiality) | Press releases, marketing materials |
| **Sensitive** | Could cause **some harm** if exposed — encrypted **at rest and in transit** | Internal emails, employee directories |
| **Confidential** | Would cause **significant harm** if disclosed — business-level confidentiality | Financial reports, strategic plans, trade secrets |
| **Restricted** | Has **explicit handling rules** attached, often due to **legal or regulatory requirements** | Cardholder data under **PCI-DSS**, PHI under HIPAA |
| **Critical** | So important that loss or exposure causes **severe damage** to the organization | Core IP, master encryption keys, disaster recovery plans |

**Government / Military classification (lowest → highest):**

| Level | Disclosure impact | Example |
|-------|------------------|---------|
| **Confidential** | Lowest classified level — could cause **damage** to national security | Diplomatic cables |
| **Secret** | Could cause **serious damage** to national security | Military deployment plans |
| **Top Secret** | Could cause **exceptionally grave damage** to national security | Nuclear weapons data, intelligence sources |

> 🔑 **Data owner = picks the classification. Data custodian = enforces the protection.** If the exam asks "who determines the classification level?" → **data owner** (the business stakeholder), NOT IT.

> 🔑 **Government levels: Confidential < Secret < Top Secret.** Remember the damage escalation: damage → serious damage → **exceptionally grave** damage.

> 🔑 **Restricted ≠ highest.** Restricted means **regulated data with legal handling rules** (PCI-DSS, HIPAA). Critical is about **organizational impact**. The exam may try to confuse these.

---

## 3. Masking & Tokenization

Both solve the same basic problem: **protecting sensitive data by replacing it with something safe** — but they work differently.

**Masking:**

Replaces characters with **placeholders** (e.g., `1234-5678-9012-3456` → `****-****-****-3456`). **One-way process — cannot be reversed.**

| Type | How it works | Use case |
|------|-------------|----------|
| **Static masking** | Masked version is **permanently stored**, replacing the real data entirely | **Dev and test environments** — developers work with realistic but fake data |
| **Dynamic masking** | Applied **on the fly** at display time — the real value stays in the database, but users see the masked version | **Production systems** — different users see different levels of masking based on their role |

**Tokenization:**

Swaps the real value with a **substitute token** — the mapping between token and real value is stored in a secure **token vault**. Unlike masking, tokenization **is reversible** (if you have access to the vault).

| Aspect | Detail |
|--------|--------|
| **How it works** | Real value → random token. The token has **no mathematical relationship** to the original |
| **Reversible?** | ✅ Yes — with access to the token vault |
| **Key use case** | **Payment processing** — Apple Pay, Google Pay use tokenization so merchants never see your real card number |

**Masking vs Tokenization:**

| | Masking | Tokenization |
|--|--------|-------------|
| **Reversible?** | ❌ No — one-way | ✅ Yes — via token vault |
| **Original data** | Destroyed (static) or hidden (dynamic) | Stored securely in the vault |
| **Best for** | Dev/test environments, display redaction | Payment systems, data-in-use protection |

> 🔑 **Masking = one-way, can't get original back. Tokenization = reversible via vault.** If the exam asks "which technique allows the original value to be retrieved?" → **tokenization**.

> 🔑 **Apple Pay / Google Pay = tokenization.** Your real card number is swapped with a token — the merchant never sees it.

> 🔑 **Static masking = dev/test. Dynamic masking = production.** If the exam says "developers need realistic data without exposing real PII" → **static masking**.

---

## 4. Encryption & Hashing

Two fundamental techniques — one protects **confidentiality**, the other verifies **integrity**.

**Encryption:**

A **reversible** mathematical transformation that turns readable **plaintext** into unreadable **ciphertext** using an algorithm and a **key**. Protects **confidentiality** of data.

| Type | How it works | Example |
|------|-------------|---------|
| **Symmetric encryption** | **One key** both encrypts and decrypts the data — same key on both sides | AES, DES, 3DES |
| **Asymmetric encryption** | **Two different keys** — one key encrypts, a different key decrypts (public key + private key) | **RSA**, ECC, Diffie-Hellman |

| | Symmetric | Asymmetric |
|--|-----------|-----------|
| **Keys** | 1 shared key | 2 keys (public + private) |
| **Speed** | ✅ Fast | ❌ Slower |
| **Key distribution problem** | ❌ Yes — how do you safely share the one key? | ✅ No — public key can be shared openly |
| **Best for** | Bulk data encryption | Key exchange, digital signatures, small data |

**Hashing:**

A **one-way** mathematical function that takes any input of any size and produces a **fixed-length output** called a **hash digest**. There is **no key** — it cannot be reversed.

| Aspect | Detail |
|--------|--------|
| **Reversible?** | ❌ No — one-way, no key to reverse |
| **Output** | Always the same **fixed length** regardless of input size |
| **Purpose** | Verifying **integrity** — has the data been tampered with? |
| **How it works** | Hash the original → store the hash → hash again later → compare. If hashes match, data is unchanged |

**Encryption vs Hashing:**

| | Encryption | Hashing |
|--|-----------|---------|
| **Reversible?** | ✅ Yes — with the key | ❌ No — one-way |
| **CIA focus** | **Confidentiality** | **Integrity** |
| **Uses a key?** | ✅ Yes | ❌ No |
| **Output size** | Varies with input | Always **fixed length** |

> 🔑 **Encryption = confidentiality (CIA). Hashing = integrity (CIA).** If the exam asks "which ensures data hasn't been modified?" → **hashing**. "Which ensures data can't be read?" → **encryption**.

> 🔑 **Symmetric = 1 key, fast, bulk data. Asymmetric = 2 keys, slower, key exchange.** If the exam says "encrypting a large database" → **symmetric**. "Securely exchanging keys over the internet" → **asymmetric**.

> 🔑 **RSA = asymmetric.** If the exam mentions RSA → two keys (public/private pair).

---

## 5. Data States

Data moves through different states and is not always at rest — each state faces **different threats** and requires **different protections**.

**The three data states:**

| State | What it means | Key threats | Key protections |
|-------|--------------|-------------|-----------------|
| **Data at rest** | Data stored persistently on any medium — **not actively moving or being used** (hard drives, databases, backups, USB drives) | High-value target because it's **static** — attackers have time to find and extract it | **Full-disk encryption (FDE)**, file/folder-level encryption, **KMS** (Key Management Service) in cloud, access controls, physical security |
| **Data in transit** | Data **moving** from one location to another via wired network, wireless network, or the internet | **Traffic sniffing**, on-path attacks (man-in-the-middle), session hijacking | **TLS**, **SSH**, **IPsec**, **FTPS** — encrypt the communication channel |
| **Data in use** | Data being **actively processed** by an application or held in **memory** (RAM) | Hardest to protect — data must be **readable** for the system to operate on it | **AMD SEV**, **Intel SGX** (hardware enclaves), **homomorphic encryption** |

**Deep dive — Data in use protections:**

| Technology | What it does |
|-----------|-------------|
| **AMD SEV (Secure Encrypted Virtualization)** | Encrypts VM memory so even the hypervisor can't read it |
| **Intel SGX (Software Guard Extensions)** | Creates secure **enclaves** in memory — isolated regions that even the OS can't access |
| **Homomorphic encryption** | Advanced technique that allows **mathematical operations on ciphertext** without decrypting it first — the data stays encrypted even while being processed |

> 🔑 **Data at rest = encryption. Data in transit = TLS/SSH/IPsec. Data in use = hardest to protect.** The exam tests which protection matches which state.

> 🔑 **Homomorphic encryption** = compute on encrypted data without decrypting. If the exam asks "which technique allows processing data without exposing plaintext?" → **homomorphic encryption**.

> 🔑 **KMS (Key Management Service)** is the cloud answer for data-at-rest key management. If the exam says "managing encryption keys for cloud-stored data" → **KMS**.

---

## 6. Anonymization Methods

Techniques used to **strip identifying information** out of a dataset so the data can still be **useful without exposing the people behind it**.

**Four methods:**

| Method | What it does | Example |
|--------|-------------|---------|
| **Filtering** | **Removes specific fields, columns, or records** from a dataset before it's used or shared | Drop the "Name" and "SSN" columns before sharing a dataset with researchers |
| **De-identification** | Removes personal identifiers so the data **cannot be traced back** to the person behind it | Replace names with codes, generalize ages to ranges |
| **Obfuscation** | Makes data **unclear or unintelligible** so that even if an unauthorized person sees it, they **cannot extract meaning** from it | Scrambling text, adding noise to data |
| **Data transposition** | **Rearranges or restructures** data so the **relationships between fields are changed**, making it harder to interpret | Shuffling column values across rows so no row represents a real person |

**De-identification techniques:**

| Technique | What it does |
|-----------|-------------|
| **Masking** | Replaces characters with placeholders (****) |
| **Generalization** | Replaces specific values with broader categories (age 27 → "20-30") |
| **Pseudonymization** | Replaces identifiers with **fake but consistent substitutes** (John Smith → Subject-0042) — mapping exists but is stored separately |

**HIPAA Safe Harbor Method:**

Lists **18 specific identifiers** that must be removed for health data to be considered de-identified — names, dates, phone numbers, SSNs, medical record numbers, etc. If all 18 are removed → data qualifies as de-identified under HIPAA.

> 🔑 **Filtering = remove columns/fields. De-identification = remove identity. Obfuscation = make unreadable. Transposition = rearrange relationships.** Each does something different — the exam may ask you to pick the right one for a scenario.

> 🔑 **HIPAA Safe Harbor = 18 identifiers.** If the exam asks "how many identifiers must be removed for HIPAA de-identification?" → **18**.

> 🔑 **Pseudonymization ≠ anonymization.** Pseudonymized data can still be **re-identified** if someone has the mapping table. Truly anonymized data **cannot** be reversed.

---

## 7. Data Protection Roles

Different people handle different aspects of data — the exam tests who does what.

| Role | Responsibility | Key detail |
|------|---------------|------------|
| **Data owner** | Senior executive responsible for data security — makes **strategic decisions** about the data | Decides classification level, NOT the IT team |
| **Data custodian** | Handles **day-to-day technical operations** — the systems where data is stored and maintained | IT team — implements encryption, backups, access controls |
| **Data steward** | Focuses on data **quality, consistency, and accuracy** | Cleans duplicates, ensures correct labeling — the **Subject Matter Expert (SME)** for the data |
| **Data operator** | Person or system that **performs specific operations** on data | Collecting data, processing data, storing data — the hands-on workers |
| **Data controller** | Entity (usually an org) that decides **why** personal data is collected and **how** it will be processed | **GDPR concept** — legally accountable for compliance |
| **Data processor** | A **third party** that processes personal data **on behalf of** the data controller | Cloud provider storing your customer data = processor |
| **Data subprocessor** | A **fourth party** hired **by the processor** to help with processing | Processor outsources part of the work to another company |

**Chain of accountability (GDPR):**

```
Data Controller (decides why & how)
  → Data Processor (third party, processes on their behalf)
    → Data Subprocessor (fourth party, hired by processor)
```

> 🔑 **Data owner = strategic decisions. Data custodian = technical implementation. Data steward = data quality.** If the exam asks "who ensures data is accurate and free of duplicates?" → **data steward**.

> 🔑 **Data controller vs Data processor** is a GDPR distinction. **Controller = decides why and how. Processor = does the work on their behalf.** The controller is **legally accountable**.

> 🔑 **Subprocessor = processor's processor.** If the exam says "a cloud provider hired another company to handle storage" → the cloud provider is the **processor**, the hired company is the **subprocessor**.

---

## 8. Data Handling

Data handling **bridges policy and practice** — it's how classification rules get applied in the real world.

| Practice | What it means | Key details |
|----------|--------------|-------------|
| **Endpoint** | Any device that creates, stores, or processes data (laptops, phones, servers, IoT) | **Most data leakage happens at endpoints** — use **DLP (Data Loss Prevention)** and **full-disk encryption** |
| **Marking & Labeling** | Attaching a **visible or machine-readable label** to data that identifies its classification and handling rules | Examples: watermarks on documents, classification headers ("CONFIDENTIAL"), metadata tags |
| **Geofencing** | Controls **where** data can be accessed from and stored, based on geographic boundaries | Two types below |
| **Data location** | The actual **physical or logical location** where data is stored | Which data center, which country, which cloud region |
| **Data placement** | Deciding **where to put** each piece of data based on **cost, sensitivity, performance, and compliance** | Sensitive data on encrypted storage; archival data on cheaper cold storage |

**Geofencing types:**

| Type | What it does | Example |
|------|-------------|---------|
| **Access-based geofencing** | Only allows data access **from certain regions** | Block logins from outside the country |
| **Storage-based geofencing** | Ensures data **resides only in approved regions** | EU customer data must stay in EU data centers (GDPR compliance) |

> 🔑 **Endpoints = biggest data leakage risk.** If the exam asks "where does most data leakage occur?" → **endpoints**. The fix = **DLP + full-disk encryption**.

> 🔑 **Geofencing = geographic restriction.** Access-based = who can reach it from where. Storage-based = where the data physically lives. If the exam says "ensure EU data stays in EU data centers" → **storage-based geofencing**.

> 🔑 **Marking ≠ classification.** Classification is the **decision** about how sensitive data is. Marking/labeling is the **visible tag** that communicates that decision to everyone who handles it.

---

## 9. Data Management Lifecycle

Every piece of data goes through a lifecycle — from the moment it's **created** to the moment it's **destroyed**.

| Stage | What happens | Key controls |
|-------|-------------|-------------|
| **1. Creation (Collection)** | Data enters the organization — generated internally or collected externally | **Classify and label** immediately, encrypt if necessary, ensure **compliance** with regulations governing collection |
| **2. Management (Use/Maintenance)** | Data is read, updated, analyzed, and incorporated into business processes | Access controls, audit logging, integrity checks — ensure only authorized users can read/modify |
| **3. Distribution** | Data leaves its primary location and moves somewhere else — data is **in motion** | **TLS** and other encryption protocols for transit, **DLP** to prevent unauthorized sharing |
| **4. Retention** | Data is kept for a **defined period** after it's no longer in active use but before destruction | Follow **legal compliance** requirements for how long to keep it, maintain **backups** |
| **5. Destruction** | Data is **permanently destroyed** when no longer needed | Methods below |

**Data destruction methods:**

| Method | How it works | Use case |
|--------|-------------|----------|
| **Cryptographic erasure** | Destroy the **decryption key** — the encrypted data becomes permanently unreadable | Cloud environments, encrypted drives — fast and effective |
| **Secure overwrite** | Overwrite data with random patterns using tools that meet **NIST 800-88** standards | Traditional hard drives — ensures data can't be recovered |
| **Physical destruction** | **Shredding, degaussing, or incinerating** the storage media | End-of-life hardware, highest security requirements |
| **Cloud destruction** | Document the removal process and obtain **certification** from the cloud provider | Cloud-hosted data — you can't physically touch the hardware |

> 🔑 **Lifecycle order: Create → Manage → Distribute → Retain → Destroy.** The exam may ask you to put these in order or identify which stage a scenario falls into.

> 🔑 **Cryptographic erasure = destroy the key, not the data.** If the exam says "fastest way to make encrypted data permanently unreadable" → **destroy the encryption key (cryptographic erasure)**.

> 🔑 **NIST 800-88** is the standard for secure media sanitization. If the exam asks "which standard governs data destruction?" → **NIST 800-88**.

> 🔑 **Classify at creation, not later.** If the exam asks "when should data be classified?" → **at the moment of creation/collection**.

---

## 10. Data Compliance

Regulatory frameworks that tell organizations **what they must do** with specific types of data.

| Regulation | Full name | What it covers | Key details |
|-----------|-----------|---------------|-------------|
| **HIPAA** | Health Insurance Portability and Accountability Act | **Protected Health Information (PHI)** that can tie back to an individual | Governs healthcare providers, insurers, and their business associates |
| **GDPR** | General Data Protection Regulation | **Personal data of EU residents** | Defines roles of **data controller** and **data processor**, requires a **lawful basis** for processing data, right to be forgotten |
| **PCI-DSS** | Payment Card Industry Data Security Standard | **Payment card data** (credit/debit card numbers) | **Not a government law** — it's a **contractual standard** imposed by major card companies (Visa, Mastercard, etc.) |
| **GLBA** | Gramm-Leach-Bliley Act | How **financial institutions** handle **non-public personal data** about their customers | Customers can **opt out** of sharing certain data; institutions must disclose data-sharing practices |
| **COPPA** | Children's Online Privacy Protection Act | **Online collection of personal information** from children **under age 13** | Parents have the **right to review** collected data; organizations need **parental permission** before collecting |

**Quick reference — regulation to data type:**

| Data type | Regulation |
|-----------|-----------|
| Health data (PHI) | **HIPAA** |
| EU personal data | **GDPR** |
| Payment cards | **PCI-DSS** |
| Financial customer data | **GLBA** |
| Children under 13 | **COPPA** |

> 🔑 **PCI-DSS is NOT a law** — it's a contractual industry standard. If the exam asks "which compliance framework is not a government regulation?" → **PCI-DSS**.

> 🔑 **GDPR = data controller + data processor + lawful basis.** If the exam mentions EU data protection or the right to be forgotten → **GDPR**.

> 🔑 **GLBA ≠ GLBA.** Don't confuse **GLBA** (financial institutions) with **HIPAA** (health). Both protect personal data but in different industries.

> 🔑 **COPPA = under 13 + parental consent.** If the exam says "a website collects data from 12-year-olds without parental permission" → **COPPA violation**.