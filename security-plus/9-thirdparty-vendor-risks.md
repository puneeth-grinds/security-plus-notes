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

## 3. Agreement Types

1. Memorandum of understanding 
- a written declaration of mutual intent between two or more parties 

2. Memorandum of agreement
- Describes a cooperative relationship and spells out specific roles, responsibilities and obligations of eacgh partie 

3. non disclousre sgareement
- Legal binding that requires parties t keep certtain information or data confidential 

4. Master servive agreement 
- Framework that governs the ongoing relationship between two parties 

5. statement of work 
- Talks about the specific work that the provider will work on and also talk about deliverables, timeline, milestones etc.

6. 