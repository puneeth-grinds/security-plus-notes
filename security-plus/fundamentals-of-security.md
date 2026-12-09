# Domain 1 — General Security Concepts (12%) - Fundamentals Of Security

---

## Information Security vs Information System Security

| Term | Definition |
|------|-----------|
| **Information Security** | Protecting **data itself** from unauthorized access, modification, disclosure or destruction |
| **Information System Security** | Protecting the **systems** that store, process and transmit data (servers, disks, laptops) |

---

## 1. Threats, Vulnerabilities & Risk

> **We exist to prevent threats exploiting vulnerabilities in our systems**

| Term | Definition | Example |
|------|-----------|---------|
| **Threat** | Anything with the **potential to cause harm** — intentional or unintentional | Hacker, ransomware, natural disaster |
| **Vulnerability** | A **weakness** in a system, process, or person that a threat can exploit | Password "1234", unpatched server |
| **Risk** | Likelihood of a **threat successfully exploiting a vulnerability** + the impact | Threat × Vulnerability = Risk |

> 🔑 Threat + no vulnerability = low risk. Vulnerability + no threat = low risk.

### Four ways to deal with risk

| Response | What it means | Example |
|----------|--------------|---------|
| **Mitigate** | Add controls to reduce the chance | Install a firewall |
| **Transfer** | Shift risk to someone else | Buy cyber insurance |
| **Avoid** | Stop doing the risky activity | Shut down the exposed service |
| **Accept** | Live with the risk (cost of fix > impact) | Low-impact, low-likelihood issue |

---

## 2. CIA Triad

### Confidentiality
> **Protecting information from unauthorized access or disclosure**

How we maintain it:
- **Encryption** — plaintext → ciphertext using algorithm + key
- **Access Controls** — who can see what (usernames, passwords, permissions)
- **Data Masking** — replace sensitive data with same-format dummy characters
- **Physical Security** — locks on server rooms, badge access
- **Training** — phishing simulations, security awareness

### Integrity
> **Data has not been altered, tampered or destroyed by anyone unauthorized**

How we maintain it:
- **Hashing** — fixed-length value from a mathematical function
- **Digital Signatures** — confidentiality + proof of origin
- **Checksums** — simpler algorithm, smaller value than hash
- **Access Controls** — role-based access to sensitive data
- **Audits** — review logs and config changes

> 🔑 **Exam keyword: Integrity = Hashing**

### Availability
> **Systems and data are up and running when authorized users need them**

How we maintain it:
- **Server Redundancy** — load balancers, failover servers
- **Data Redundancy** — backup copies of data
- **Network Redundancy** — multiple paths for data to travel
- **Power Redundancy** — UPS, backup generators
- **Fault Tolerance** — system keeps running if a component fails
- **Resilience** — system recovers quickly after failure

> 🔑 **Exam keyword: Availability = Redundancy**

---

## 3. Non-Repudiation
> **Undeniable proof that a specific person or system performed a specific action**

How: **Digital Signatures** + **Audit Trails**

**Digital Signature** = hash the message → encrypt the hash with sender's **private key**

---

## 4. AAA Framework — Authentication, Authorization, Accounting

### Authentication
> **Verifying who someone claims to be**

Five authentication factors:

| Factor | Type | Example |
|--------|------|---------|
| Something you **know** | Knowledge | Password, PIN |
| Something you **have** | Possession | Authenticator app, smart card |
| Something you **are** | Biometric | Fingerprint, face scan |
| Something you **do** | Behavioral | Typing pattern, gait |
| Somewhere you **are** | Location | GPS, IP geolocation |

> Using one factor = **SFA**. Using two+ different factors = **MFA**.

### Authorization
> **What an authenticated user is allowed to do**

| Type | How it works |
|------|-------------|
| **RBAC** (Role-Based) | Access based on job role (admin, analyst, viewer) |
| **Rule-Based** | Access based on rules (certain IP, time of day) |
| **ABAC** (Attribute-Based) | Access based on attributes (department + clearance + location) |
| **DAC** (Discretionary) | Resource **owner** decides who else can access |
| **MAC** (Mandatory) | Access based on **classification labels** — user clearance must match or exceed data label |

### Accounting
> **Logging and tracking who did what and when**

How: Audit trails, log monitoring, forensic analysis

---

## 5. Defense in Depth
> **Multiple overlapping security layers — if one fails, others still protect**

| Layer | What goes here |
|-------|---------------|
| **Perimeter** | Firewalls, WAF, DDoS protection |
| **Network** | Microsegmentation, VLANs — control which system talks to which |
| **Endpoint** | Antivirus, EDR, application whitelisting |
| **Application** | Code reviews, patching, input validation |
| **Data** | DLP (Data Loss Prevention), encryption at rest |
| **IAM** | MFA, SSO, identity governance |
| **Human** | Security awareness training, phishing simulations |

---

## 6. Least Privilege
> **Give the minimum access needed to do the job — nothing more**

How to achieve it:
- **RBAC** — assign permissions by role
- **JIT Access** — temporary elevated access, auto-expires
- **Separation of Duties** — no single person controls an entire process
- **Regular Access Reviews** — audit who has access to what

---

## 7. Zero Trust
> **Never trust, always verify — no user or system is trusted by default**

Key principles:

| Principle | What it means |
|-----------|--------------|
| **Adaptive Identity** | Continuously verify identity based on context (device, location, behavior) |
| **Threat Scope Reduction** | Microsegmentation — limit how far an attacker can move |
| **Policy-Driven Access** | Access decisions based on policies (country, device health, role) |
| **Secure Zones** | Most sensitive data is isolated and needs extra verification |

## 8. Security Controls
> **Any safeguard or countermeasure put in place to reduce risk to an organization's information, systems, or assets — protects CIA**
 
| Type | What it is | Example |
|------|-----------|---------|
| **Technical** | Implemented through hardware, software, or firmware | Firewalls, encryption, antivirus, IDS |
| **Physical** | Tangible, real-world security measures | Cameras, gates, locks, fences, guards |
| **Managerial** | Policies and frameworks set by leadership | Risk assessments, security policies, frameworks |
| **Operational** | Day-to-day processes executed by people | Patching, backups, incident response, change management |

## 9. Security Control Types
> **Controls are also classified by what they do — their purpose/function**
 
| Type | What it does | Example |
|------|-------------|---------|
| **Preventative** | Blocks incidents **before** they occur | Firewall, MFA, encryption, locked doors |
| **Deterrent** | Discourages attackers from even attempting | Warning signs, security cameras, login banners |
| **Detective** | Discovers something is happening or has happened | IDS, log monitoring, SIEM alerts, motion sensors |
| **Corrective** | Limits damage and restores systems **after** an attack | Restoring backups, patching the exploited vuln, reimaging |
| **Compensating** | Alternative when the primary control can't be implemented | Using MFA when password policy can't be enforced |
| **Mitigating** | Reduces the **severity/impact** despite other defenses | Network segmentation limiting blast radius |
| **Directive** | Policies and procedures that guide human behavior | Acceptable use policy, security training requirements |