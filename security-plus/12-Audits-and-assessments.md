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

---

## 5. Gap Analysis and Benchmarking

### Gap Analysis

Compares the org's **current state** to a **target state**.

| Step | What to do |
|------|-----------|
| **1. Define Target State** | Usually a framework, standard, or regulation |
| **2. Assess Current State** | Evaluate the systems and controls you have now |
| **3. Identify Gaps** | Line up current vs target **control by control** |
| **4. Remediation Roadmap** | Plan to close the gaps |

### Benchmarking

Compares the org's performance to **peers or industry standards**.

| Type | What it compares to |
|------|-------------------|
| **Peer Benchmarking** | Other organizations of **similar size** |
| **Standard Benchmarking** | Recognized **frameworks or standards** (e.g., NIST, ISO 27001) |

> 🔑 **Gap analysis = where are WE falling short? Benchmarking = how do we compare to OTHERS?**

> 🔑 **Gap analysis leads to a remediation roadmap.** No roadmap = you found the gaps but didn't plan to fix them.

---

## 6. Penetration Testing

**Authorized simulated cyber attacks** against systems and applications.

### Why Pen Test?

| Purpose | What it does |
|---------|-------------|
| **Identify Vulnerabilities** | Find exploitable vulns and see the **impact** |
| **Validate Existing Controls** | Check if current setups **block or alert** on simulated attacks |
| **Satisfy Regulatory Requirements** | Standards like PCI-DSS require **regular pen testing** |
| **Train the Defenders** | Give security teams **live scenarios** to practice against |
| **Demo Risk to Executives** | Show leadership where to **allocate budget** |

### Pen Test Phases

| Phase | What happens |
|-------|-------------|
| **1. Planning** | Most critical — determines success. Defines **time window, scope, and techniques** |
| **2. Execution** | Actual testing occurs — begins with **reconnaissance** |
| **3. Reporting** | Detailed report of execution, **evidence, and results** |

> 🔑 **Planning phase determines pen test success.** Bad scope = bad results, no matter how skilled the tester.

> 🔑 **Pen testing is authorized.** Without authorization, it's just hacking. The rules of engagement define what's allowed.

---

## 7. Pen Test Methodologies

### Environment Knowledge

| Type | Old Name | What the tester knows |
|------|----------|----------------------|
| **Known Environment** | White box | **Complete information** about the environment |
| **Partially Known Environment** | Grey box | **Partial details** given to the tester |
| **Unknown Environment** | Black box | **No information** about the environment |

- Unknown = most **time and expensive** but most **realistic**
- Known = less **time and less expensive**

### Team Types

| Team | Role |
|------|------|
| **Red Team (Offensive)** | Attempts to **break into** the org |
| **Blue Team (Defensive)** | Responsible for **detecting and stopping** attacks |
| **Purple Team (Integrated)** | Brings **both teams together** to collaborate and improve |
| **Physical Pen Test** | Tests the **physical security** of the org (locks, badges, tailgating) |

> 🔑 **Known/Unknown/Partially Known replaced White/Grey/Black box** on the SY0-701 exam. Know both terms.

> 🔑 **Purple team = red + blue working together.** Not adversarial — collaborative improvement.

---

## 8. Reconnaissance

The first step in any pen test or attack — the tester/attacker **learns everything about the target**.

| Type | What it is | Detectable? |
|------|-----------|-------------|
| **Passive Reconnaissance** | Gathering info **without directly interacting** with the target systems | No |
| **Active Reconnaissance** | Gathering info **by interacting** with the target systems | Yes |

### Examples

| Type | Techniques |
|------|-----------|
| **Passive** | WHOIS lookups (domain owners), DNS records (mail servers, name servers) |
| **Active** | Port scanning with tools like **Nmap** (open ports, running services) |

> 🔑 **Passive = no touch, no detection. Active = touching systems, can be detected.** If the exam asks "which recon type can be detected?" → active.

> 🔑 **Nmap is the classic active recon tool.** WHOIS and DNS lookups are passive — you're querying public records, not the target's systems directly.

---

## 9. Frameworks and Standards

Provide a **standard definition of what good security looks like**.

| Framework | Who runs it | What it covers |
|-----------|-----------|----------------|
| **NIST Cybersecurity Framework** | US National Institute of Standards and Technology | Flexible, structured way to **describe and improve** an org's security goals |
| **PCI-DSS** | Major payment card orgs (not government) | Applies to any org that **processes, stores, or transmits card data** |
| **ISO 27001** | International Organization for Standardization | International standard for an **Information Security Management System (ISMS)** |
| **GDPR** | European Union | **General Data Protection Regulation** — protects personal data of people living in the EU |
| **HIPAA** | US Government | **Health Insurance Portability and Accountability Act** — secures personal health records |

> 🔑 **NIST = flexible US framework. PCI-DSS = card data. ISO 27001 = international ISMS. GDPR = EU personal data. HIPAA = US health records.**

> 🔑 **PCI-DSS is NOT a government standard** — it's created by the payment card industry (Visa, Mastercard, etc.). GDPR and HIPAA are government regulations.

---

## 10. Functional and Behavioral Testing

### Functional Testing

Does the system **work as designed**?

| Type | What it tests |
|------|--------------|
| **Unit Testing** | Individual **components** in isolation |
| **Integration Testing** | Multiple **components working together** |
| **System Testing** | **End-to-end** functionality of the entire system |
| **UAT (User Acceptance Testing)** | **Real users** verify it meets their requirements |
| **Regression Testing** | Re-run previous tests to ensure **nothing is broken** after changes |

### Behavioral Testing

How does the system **behave under real-world conditions**?

| Type | What it tests |
|------|--------------|
| **Usability Testing** | How **real users interact** with the system |
| **Performance / Load Testing** | How the system behaves under **heavy load** |
| **Stress Testing** | At what point the system **breaks** |
| **Negative Testing** | Whether the system **handles bad input gracefully** or crashes |
| **Fuzz Testing** | Automatically generates **large volumes of random/malformed input** and feeds them to the program |

> 🔑 **Functional = does it work? Behavioral = how does it behave?** Unit→Integration→System→UAT is the functional testing order from smallest to largest scope.

> 🔑 **Fuzz testing is automated.** It throws random junk at the application to find crashes and vulnerabilities — no human writes each input.