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

## 4. Internal and External audits
- Internal audit is conducted by the orgs own internal audit or security team and checks if thr system i operating effectively 

1. Compliance audit
- checks if the org is meeting a specific law or regulatory requirement 

2. Audit committe ovesight 
- A subcommitte of the baord of mements of the org who are recponsile for over seeing the integrity of the org financial controls and compliance 

3. Self assessment 
- Business or team evaluates its own system before the internal/external audit 

2 External audits
- Parties done outside the org

1. Examination
- A detaile inspection performed by a 

2. External assessment
- DEtaled review done by a third party on a orgs security posture 
- Less formal and used before an actual audit

3. Regulator audit 
- Perfoemed by or on behalf on a government regulator to verify the compliance 

4. Independent 3rd patty audit 
- Performed by a qualified outside firm that has no business relation with the org 