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

## 3. Masking and Tokenization 
- Solves the same basic problem 
- Masking replaces characters with placeholder
- static masking - Masked version is permanently stored, replcaes the real data, common in dev and test env 
- Dynamic masking - Applied on the fly, real value lies in db but while being displayed it gets masked 
- Masking is a oneway process and cannot be reversed 
- Tokenization swaps the value with a substitute token 
- Used in payment, applepay can be an example 
