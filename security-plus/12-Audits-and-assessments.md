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

---

## 3. Audit Scoping

Two key questions: **what are we auditing** and **how frequently**?

### Audit Charter

A document that **authorizes the audit and defines its scope** — what's included AND what's excluded.

**Scope Creep** = audit expanding beyond what it was supposed to cover. The charter prevents this.

### Audit Frequency

What drives how often audits happen:

| Driver | Why |
|--------|-----|
| **Regulatory Requirements** | Laws/standards mandate it (e.g., PCI-DSS requires audits **twice a year**) |
| **Risk Profile** | Higher-risk systems are evaluated **more frequently** |
| **Rate of Change** | Constantly changing systems benefit from **continuous auditing** |

> 🔑 **Audit charter = scope control.** Without it, auditors can keep expanding what they examine (scope creep).

> 🔑 **Higher risk + higher change = more frequent audits.** A stable, low-risk system doesn't need monthly auditing.

---

## 4. Internal and External Audits

### Internal Audits

Conducted by the org's **own internal audit or security team** — checks if systems are operating effectively.

| Type | What it is |
|------|-----------|
| **Compliance Audit** | Checks if the org is meeting a specific **law or regulatory requirement** |
| **Audit Committee Oversight** | A subcommittee of the **board of directors** responsible for overseeing the integrity of financial controls and compliance |
| **Self-Assessment** | A business or team **evaluates its own systems** before the internal/external audit |

### External Audits

Performed by **parties outside the org**.

| Type | What it is |
|------|-----------|
| **Examination** | A **detailed inspection** performed by an external auditor |
| **External Assessment** | Detailed review by a third party on the org's **security posture** — less formal, often done **before** an actual audit |
| **Regulatory Audit** | Performed by or on behalf of a **government regulator** to verify compliance |
| **Independent Third-Party Audit** | Performed by a qualified **outside firm with no business relationship** with the org |

> 🔑 **Internal = we check ourselves. External = someone else checks us.** Self-assessment is prep work before the real audit.

> 🔑 **Independent third-party audit is the gold standard.** No business relationship = no bias = highest credibility.

## 5. Gap analysis and benchmarking 
- Gap analysis compares org current state to a target state 
1. Define the taret state 
- Usually a framework, standard or a regualtion 

2. Assess the current state and the systems we have 
3. Identify the gaps between the current state and the target by ljining the two up control by control
4. Remediation roadmap that covers the gap 

- Benchmarking compares the org perforance to its peers or recognized industry standards
 
 1. Peer benchmarking 
 - compare to other peers of the same size of your org
 
 2. Standard benchmarking 
 - Where the org compars itself to frameworks or standrds 