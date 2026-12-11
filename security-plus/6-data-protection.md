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

## 2. Data Classification
- A label that is applied to a data that tells everyone in the organization how critical is the data 
- Data owner is the person who picks the classification of the data and not the IT team as the data owner understands the criticality of the data 
- Data custodians are the IT team that provide the protection that the data classification requires

1. Public data 
- Information to anyone to see and has no restriction on it
- It can be exposed but it needs integrity protetion and not confidentiality protection 

2. Sensitive data 
- Information that can cause some harm if exposed is called as a sensitive data 
- It is encrypted at rest and transit

3. Confidential data
- Information that would cause significant harm if it were disclosed
- Business confiendtial data and not govt or military

4. Restricted data
- Information that has explicit handlinfg rules attached to it, often because of legal or regulatory requirements
 Card holder inder PCI-DSS

 5. Critical Data
 - Information so important that lost or exposure can cauyse severe damage to the organization is called Critical Data

 Government and military clasification 
 1. Confidential 
- Lowest of the three classified government levels
- Disclosure can cause damage to national security 

 2. Secret 
 - Disclouse could cause serious damage to national security 
- Military deploymenrt platys 

3. Top secret
- Cause exceptionally damage to national secyrity 
- nuclear related etc.

