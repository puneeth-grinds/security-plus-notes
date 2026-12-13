# DOMAIN 5 — Third-Party Vendor Risks

> Risks that arise when an organization **depends on outside companies** for products or services. Vendors become part of the **security perimeter**.

---

## 1. Vendor Selection

Structured process to **evaluate, compare, and choose** an outside company to provide a product or service.

### Procurement Documents

| Document | When to use |
|----------|------------|
| **RFP (Request for Proposal)** | Buyer describes the problem → vendors submit a **complete proposal** explaining how they'd solve it |
| **RFI (Request for Information)** | Org is in the **research phase** — doesn't know enough yet to write a full RFP |
| **RFQ (Request for Quote)** | Org knows **exactly what they want** — only question left is **cost** |
| **EOI (Expression of Interest)** | Early, informal check — would vendors **like to compete** for an upcoming opportunity? |

### Key Considerations

- **Due Diligence** — deep background check on the vendor **before signing a contract** (financials, security posture, reputation, compliance)
- **Conflict of Interest** — when someone involved in choosing the vendor has a **personal or financial relationship** that could improperly influence their decision

> 🔑 **RFI → RFP → RFQ** is the typical flow: research first, then full proposals, then pricing. The exam may ask which comes first when you're still exploring → **RFI**.

> 🔑 **Due diligence happens BEFORE the contract is signed.** Not after. If the exam asks "when should vendor risk assessment occur?" → before signing.

---

## 2. Service-Level Agreements (SLAs)

**SLA** = formal written agreement between a service provider and customer defining the **expected level of service**.

**SLO (Service Level Objective)** = the specific, measurable targets within an SLA.

| SLO Type | What it measures |
|----------|-----------------|
| **Availability** | Service **uptime** per month (e.g., 99.9%) |
| **Response Time** | How quickly the vendor **starts working** on an outage |
| **Resolution Time** | How quickly the problem is **fully solved** |
| **Performance** | Speed or **throughput** of the service |

> 🔑 **SLA = the contract. SLO = the measurable targets inside it.** The exam may ask "what defines the specific uptime target?" → **SLO**. "What is the formal agreement?" → **SLA**.

> 🔑 **Response ≠ Resolution.** Response = vendor acknowledges and starts working. Resolution = problem is actually fixed.

### Vendor Monitoring

- Org performs its own **service-level monitoring** and reconciles it with the **vendor's report** on a regular basis (typically monthly)
- Ensures the vendor is actually meeting the SLOs defined in the SLA

---

## 3. Agreement Types

| Agreement | What it is |
|-----------|-----------|
| **MOU (Memorandum of Understanding)** | Written declaration of **mutual intent** between two or more parties — not always legally binding |
| **MOA (Memorandum of Agreement)** | Describes a cooperative relationship — spells out **specific roles, responsibilities, and obligations** of each party |
| **NDA (Non-Disclosure Agreement)** | Legally binding — requires parties to keep certain **information confidential** |
| **MSA (Master Service Agreement)** | **Framework** that governs the ongoing relationship between two parties — covers general terms |
| **SOW (Statement of Work)** | Defines the **specific work** the provider will do — deliverables, timeline, milestones |

> 🔑 **MOU = intent (softer). MOA = obligations (stronger).** MOU says "we agree to work together." MOA says "here's exactly who does what."

> 🔑 **MSA + SOW work together.** MSA = the umbrella agreement (general terms). SOW = the specific project details under that umbrella.

---

## 4. Vendor Monitoring

Ongoing oversight of vendors **throughout the contract lifecycle**.

| Activity | What it is |
|----------|-----------|
| **Right to Audit** | Legal authority to **inspect** the vendor's environments, controls, and records |
| **Service Level Monitoring** | Measuring vendor performance **against the SLA** |
| **Vendor Registry** | Centralized **inventory of every third party** the org uses |
| **Vendor Assessment** | Periodic **re-evaluation** of a vendor's security and risk posture during the life of the contract |
| **Compliance Attestation** | Formal statement — signed by a **senior officer or independent auditor** — that the vendor meets a specific compliance standard |
| **Penetration Testing** | Hiring a tester to **attack the vendor's product** within agreed rules of engagement |

> 🔑 **Vendor monitoring is continuous, not one-time.** Due diligence happens before signing; vendor monitoring happens **throughout the contract**.

> 🔑 **Right to audit** is a contract clause — without it, the org has no legal right to inspect the vendor's controls.

---

## 5. Limitations and Constraints

Factors that limit what the org or vendor can do.

| Constraint | What it means |
|-----------|--------------|
| **Staffing** | Not enough people to manage or oversee vendor relationships |
| **Resource Availability** | Everything beyond personnel — budget, tools, infrastructure |
| **Environment** | Where and how the vendor operates — technical, physical, and operational environments |
| **Legal & Regulatory** | Regulations and compliance requirements that restrict options |
| **Geography & Jurisdiction** | Where vendor data **physically resides** and which **government rules** apply to it |
| **Financial / ROI** | The vendor relationship must make **economic sense** |
| **Vendor Lock-In** | When the cost, time, and operational pain of **switching away** from a vendor exceeds the cost of staying |

> 🔑 **Vendor lock-in** is a major exam topic. If switching costs are too high, the org loses negotiating power and flexibility. Mitigation: use open standards, avoid proprietary formats.

> 🔑 **Geography matters for compliance.** Data stored in the EU falls under GDPR regardless of where the org is headquartered.

---

## 6. Rules of Engagement

Ground rules defining what a vendor is **allowed to do**, **when** they can do it, and **how** they must do it.

| Rule | What it defines |
|------|----------------|
| **Permitted Activities** | What the vendor is **allowed** to do |
| **Scope Boundaries** | Lines the vendor must **not cross** |
| **Methodologies** | **How** the vendor will carry out the work |
| **Reporting Requirements** | How, when, and to whom the vendor **communicates** findings or status |

> 🔑 **Rules of engagement are critical for penetration testing.** Without clear scope boundaries, a pen tester could accidentally disrupt production systems or test out-of-scope assets.