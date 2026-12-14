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

## 4. Data and Privacy Policy 
- Focused on orgs data to determine how it will be classified, kept, accessed, modified and destroyed 

1. Data classification and retention policy 
- Defines the catergory of the data like publci, internal etc and its retention of it 

2. Access control policy
- how identiries are granted, permissions and authorization decision, like least privilge and seperation of duties 

3. Data disposal policy
- Describes how secure the data is destroyed when it is not longer needed 

4. Vulnerability Dusclousre policy
 - security reseached how to safely report vulnerabilities in product or systems 

5. Privacy policy
- Describes how the org colelctus, uses and shares data 
