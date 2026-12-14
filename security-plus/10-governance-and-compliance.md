# DOMAIN 5 — Governance and Compliance

> **Governance** = collection of rules, roles, and responsibilities that leadership uses to **direct the security program** and keep it aligned with business objectives.

> **Compliance** = the **proof** that the organization is following its governance.

---

## 1. Guidelines and Standards

| | Guidelines | Standards |
|--|-----------|-----------|
| **Required?** | ❌ Recommended | ✅ Required |
| **Purpose** | Help you make good decisions | Define mandatory practices |

### Guidelines (Recommended)

| Type | What it is |
|------|-----------|
| **Benchmarks** | Published, vendor-specific configuration **baselines** for measuring systems (e.g., CIS Benchmarks) |
| **Advisory** | Published warning about a specific **threat, vulnerability, or misconfiguration** |
| **Implementation Guide** | How-to document for **deploying a technology** |
| **Reference Architecture** | Recommended **design pattern** for building systems |

### Standards (Required)

| Type | What it is |
|------|-----------|
| **Baselines** | Minimum acceptable **configuration** for a system |
| **Password Standards** | Required password **length, complexity, rotation** rules |
| **Physical Security Standards** | Required **physical controls** (locks, cameras, access cards) |
| **RFC (Request for Comments)** | Formal **technical standards** the org is required to follow (e.g., internet protocols) |

> 🔑 **Guidelines = should. Standards = must.** If the exam asks "which is mandatory?" → standard. "Which is a recommendation?" → guideline.

> 🔑 **Benchmark vs Baseline:** Benchmark = vendor-published best practice to measure against. Baseline = your org's minimum required config.

---

## 2. Procedures and Plans

### The Hierarchy

| Level | Purpose |
|-------|---------|
| **Policy** | What the org **will do** |
| **Standard** | How strictly it **should be followed** |
| **Procedure** | **How** it will be done (step-by-step) |
| **Plan** | How the org will **respond if something major happens** |

### Procedures (Step-by-Step Instructions)

| Type | What it is |
|------|-----------|
| **SOP (Standard Operating Procedure)** | Documented procedure for a **routine** business or tech task — ensures nothing gets missed |
| **Runbook** | Procedure focused on **technical and operational response** (e.g., incident handling steps) |

### Plans (High-Level Response Documents)

| Type | What it is |
|------|-----------|
| **BCP (Business Continuity Plan)** | How the org will **keep running its business** during a disruption |
| **DRP (Disaster Recovery Plan)** | How the org will **recover its essential systems** after a disruption |

> 🔑 **BCP vs DRP:** BCP = keep the business running (operations focus). DRP = recover the systems (technical focus). BCP is broader; DRP is a subset of BCP.

> 🔑 **SOP vs Runbook:** SOP = routine daily tasks. Runbook = technical response procedures (often used by IT/security teams during incidents).

---

## 3. Security Policies

A policy is a **high-level document** that states the organization's **intent** — what it will do.

| Policy | What it covers |
|--------|---------------|
| **BYOD (Bring Your Own Device)** | Whether employees can use **personal devices** (phones, tablets) and under what conditions |
| **AUP (Acceptable Use Policy)** | What users are **allowed to do** with company devices and resources |
| **Clean Desk Policy** | Sensitive documents, removable media, sticky notes with passwords, and printed reports must **not be left unattended** on desks |
| **ISP (Information Security Policy)** | How the org will protect the **confidentiality, integrity, and availability (CIA)** of its data |
| **Incident Response Policy** | How the org will **detect, contain, recover from, and learn from** security incidents |

> 🔑 **Policy = intent (what). Procedure = execution (how).** A policy says "we will respond to incidents within 1 hour." A procedure says exactly who does what, step by step.

> 🔑 **AUP vs BYOD:** AUP = rules for using company resources. BYOD = rules for using personal devices for work. Both can apply to the same employee.

---

## 4. Data and Privacy Policy

Focused on the organization's data — how it will be **classified, kept, accessed, modified, and destroyed**.

| Policy | What it covers |
|--------|---------------|
| **Data Classification & Retention** | Defines data categories (Public, Internal, Confidential, etc.) and **how long** data is kept |
| **Access Control Policy** | How identities are granted permissions — **least privilege, separation of duties** |
| **Data Disposal Policy** | How data is **securely destroyed** when no longer needed |
| **Vulnerability Disclosure Policy** | How security researchers can **safely report vulnerabilities** in the org's products or systems |
| **Privacy Policy** | How the org **collects, uses, and shares** personal data |

> 🔑 **Classification drives everything.** Once data is classified, the retention, access, and disposal policies follow from it.

> 🔑 **Vulnerability disclosure ≠ incident response.** Disclosure = external researchers reporting bugs. Incident response = org handling active security events.

---

## 5. Compliance Training

**Mandatory training** provided by the org to satisfy a law, regulation, or industry requirement.

| Training Type | What it teaches |
|--------------|----------------|
| **Data Handling** | How to identify, classify, store, transmit, and destroy data based on its **sensitivity** |
| **AML / CTF (Anti-Money Laundering / Counter-Terrorism Financing)** | How to recognize and report transactions designed to **disguise illegal funds** or **finance terrorism** |
| **Anti-Bribery** | Employees must not give or accept bribes for **unfair business advantages** |

> 🔑 **Compliance training is mandatory, not optional.** It satisfies legal/regulatory requirements — failure to train can result in fines or legal liability for the org.

---

## 6. Compliance Monitoring

Monitoring whether the org is **following its own compliance rules** and documenting it.

| Method | What it is |
|--------|-----------|
| **Attestation** | A **formal signed statement** by a party confirming something is true (e.g., "we are compliant") |
| **Acknowledgement** | A formal recognition by an **individual** that they have read, understood, and agreed to follow a policy |

> 🔑 **Attestation vs Acknowledgement:** Attestation = org-level signed confirmation. Acknowledgement = individual-level "I read and agree."

---

## 7. Consequences of Non-Compliance

| Consequence | What it means |
|-------------|--------------|
| **Reputational Damage** | Loss of trust from customers, investors, and the public after a compliance failure |
| **Financial Penalties** | Monetary **fines imposed by regulators** |
| **Legal Action** | Civil lawsuits and criminal charges resulting from non-compliance |
| **Contractual Breach** | Breaking a contract with a **customer, partner, or vendor** |
| **Sanctions** | Restrictions or prohibitions imposed by a **government** on a company, individual, or country |
| **Loss of License** | The **most severe** consequence — can stop the business entirely |

> 🔑 **Severity ladder:** Reputational damage → fines → lawsuits → contract breach → sanctions → loss of license (worst).

---

## 8. Privacy Rights and Data Subjects

A **data subject** is an individual whose data is being collected, processed, and stored.

### Data Subject Rights

| Right | What it means |
|-------|--------------|
| **Right to Be Forgotten** | Data subject can request the org **delete their data** |
| **Opt-In** | Subject must **take action to allow** data use (consent first) |
| **Opt-Out** | Org can use data **unless the subject chooses to stop it** |
| **Data Correction** | Subject can ask the org to **fix incorrect data** |
| **Processing Restrictions** | Subject can **limit** how their data is processed |
| **Processing Prevention** | Subject can **completely stop** the processing of their data |

### Controller vs Processor

| Role | What they do |
|------|-------------|
| **Controller** | Decides **why** personal information is collected (purpose and rules) |
| **Processor** | Actually **processes** the collected personal information on behalf of the controller |

**Data Ownership** = who has the **legal rights** over data in an organization.

> 🔑 **Opt-In vs Opt-Out:** Opt-in = no data use until you say yes. Opt-out = data is used until you say no. Opt-in is stricter (GDPR uses opt-in).

> 🔑 **Controller vs Processor:** Controller = the decision-maker (your company). Processor = the handler (a cloud provider storing your data).

---

## 9. Legal Compliance

The obligation to follow **laws and lawful directives** that affect the organization.

### Legal Hold (Litigation Hold)

A directive to **preserve all data** related to a legal matter — no deleting, no modifying.

### Legal Orders

| Type | What it does |
|------|-------------|
| **Subpoena** | Compels the **production of documents** |
| **Search Warrant** | Authorizes seizure of **specific evidence** |
| **Court Order** | Requires almost **any action** a court has authority to order |
| **National Security Letter (NSL)** | Special instrument used by the **FBI** to obtain certain records **without a court order** |

**Data Retention Requirements** = laws and regulations that mandate **how long** specific categories of data must be kept.

> 🔑 **Legal hold = don't touch anything.** Once a legal hold is in place, normal retention/disposal policies are overridden — you keep everything relevant.

> 🔑 **NSL is unique:** It's the only one that does NOT require a court order — it comes directly from the FBI.