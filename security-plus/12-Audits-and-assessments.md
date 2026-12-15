# DOMAIN 5 — Audits and Assessments

> How the org **proves** to customers, regulators, and the board of directors that the security program is working.

---

## 1. Data Gathering

Four data-gathering mechanisms for audits and assessments.

| Method | What it is |
|--------|-----------|
| **Sampling** | Selecting a **representative subset** of data, transactions, or systems from a larger population to draw conclusions |
| **Questionnaires & Surveys** | A set of questions sent by the auditor to **employees and system owners** |
| **Interviews** | One-on-one or small group sessions where the auditor questions **SMEs or system owners** |
| **Assertion** | A **formal statement by management** or a system owner that something is true |

### Sampling Types

| Type | How it works |
|------|-------------|
| **Statistical Sampling** | **Random** selection — each item has an **equal chance** of being picked |
| **Judgmental Sampling** | Auditor **picks risky or unusual items** deliberately |

> 🔑 **Statistical = unbiased, random. Judgmental = targeted, risk-based.** If the exam asks "which sampling method ensures equal chance?" → statistical.

> 🔑 **Assertion ≠ proof.** An assertion is management *claiming* something is true — the auditor still has to verify it.

---

## 2. References and Sources

Three reference models used in security assessments.

### 1. MITRE ATT&CK Framework

A globally accessible **knowledge base of adversary tactics, techniques, and procedures (TTPs)**. Maintained by MITRE Corporation and updated continuously.

### 2. Cyber Kill Chain (7 Stages)

| Stage | What happens |
|-------|-------------|
| **1. Reconnaissance** | Attacker **gathers information** about the target |
| **2. Weaponization** | Creating a **malicious payload** |
| **3. Delivery** | **Sending** the payload to the target |
| **4. Exploitation** | Payload is **triggered** |
| **5. Installation** | Malware **establishes itself** on the system |
| **6. Command & Control (C2)** | Connecting back to the **attacker's infrastructure** |
| **7. Actions on Objectives** | The **intent** behind the attack (data theft, destruction, etc.) |

### 3. Diamond Model of Intrusion Analysis

Four corners of every attack — like a diamond:

| Corner | What it represents |
|--------|-------------------|
| **Adversary** | The group **conducting** the attack |
| **Capability** | The tool or technique **used** to perform the attack |
| **Infrastructure** | The systems **used to conduct** the attack |
| **Victim** | The system/entity **being exploited** |

> 🔑 **MITRE ATT&CK = what attackers do. Kill Chain = attack stages in order. Diamond Model = the four elements of any attack.**

> 🔑 **Kill Chain order matters for the exam.** Recon → Weaponize → Deliver → Exploit → Install → C2 → Actions.

## 3. Audit scoping 
- It talks on two questions, what are we auditing adn how frequently are we gonna do it 
- audit scoping talk about what is included and also what is excluded in auditng 

1. Audit charter
- Document that authorizes the audit amd its scope 
- Prevents scopre creep - Auditing expanding than what it needs to have 

2. Audit frequency 
- How frequenetly the audit is done 

1. regulatory-requirements 
- Based on th regulatory requireents that audit needs to happen PCI-DSS 2 times a year 
2. Risk profile
- Risk or the severity of the system. Risk systems are evalutated more fequently 
3. Rate of change 
- For a constant changing syste it is beter to havre contunous auituing 
'