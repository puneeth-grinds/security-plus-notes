# DOMAIN 1 & 4 — Asset and Change Management

> **Asset Management** = the process of identifying, tracking, and maintaining hardware, software, and data assets the org owns.

> **Change Management** = a structured approach to introduce modifications into the environment without breaking it.

---

## 1. Asset Management Lifecycle

Describes how an asset moves from an idea → something we use → something we get rid of.

| Phase | What happens |
|-------|-------------|
| **Planning & Scoping** | Define the problem, what kind of asset, how many, and what **security** it needs |
| **Acquisition & Procurement** | Acquisition = **obtaining** the asset. Procurement = the **broader process** around it (vendor selection, contracts, approvals) |
| **Assignment & Accounting** | Assignment = attaching the asset to a **person, team, or department**. Accounting = recording it in **inventory** with all details |
| **Monitoring & Asset Tracking** | Day-to-day operational phase — **longest phase** — tracking health, location, and who has it |
| **Disposal & Decommissioning** | Data sanitization, hardware destruction, removing from inventory, **certificate of destruction** |

**Ghost Asset** = an asset that exists **physically** but has **no record** in the inventory.

> 🔑 **Acquisition vs Procurement:** Acquisition = the act of getting it. Procurement = the full process (budgets, vendors, approvals, contracts).

> 🔑 **Ghost assets are a security risk.** No record means no patching, no monitoring, no accountability.

---

## 2. Asset Acquisition and Tracking

### Procurement Methods

| Method | When to use |
|--------|-----------|
| **Company Credit Card** | Fast, **small purchases** |
| **Individual Purchase (Reimbursement)** | Employee buys it, org pays them back |
| **Purchase Orders (PO)** | **Large volume** orders — payment on terms like NET 15, NET 30, or NET 60 |

### Assignment & Accounting

- **Assignment** = attach the asset to a **person, team, or group**
- **Accounting** = record all details in **inventory**

### Monitoring vs Tracking

| | Focus |
|--|-------|
| **Monitoring** | Tracking the **health and performance** of the asset |
| **Tracking** | Tracking its **location and who owns it** |

**Enumeration** = systematically **discovering all devices** connected to a network.

> 🔑 **PO vs Credit Card:** Credit card = quick small buys. PO = formal large purchases with payment terms (NET 30 = pay within 30 days).

> 🔑 **Enumeration finds what you don't know about.** It's how you discover ghost assets and unauthorized devices on your network.

---

## 3. Asset Disposal

Disposing of assets in a standard way to meet **compliance** and ensure no breaches from that asset.

| Method | What it does |
|--------|-------------|
| **Data Sanitization** | Broad category — making data **unrecoverable** from a storage medium |
| **Data Wiping** | **Overwriting** existing data so original data cannot be recovered |
| **Degaussing** | Uses a **degausser** (powerful magnetic device) to randomize the magnetic domains — destroys data on magnetic media |
| **Physical Destruction** | Ensures the device **cannot be reused** at all |
| **Shredding** | Cuts the device into **smaller fragments** |

**Certificate of Destruction** = formal document confirming the asset was properly destroyed. Can be issued by an **internal team or third party**.

> 🔑 **Degaussing only works on magnetic media** (HDDs, tapes). It does NOT work on SSDs or flash drives — those need wiping or physical destruction.

> 🔑 **Certificate of destruction = proof.** Without it, you can't prove the data was properly disposed of for compliance/audit purposes.

---

## 4. Change Management Process

A structured approach to **review, approve, and track** every modification made to the environment.

### Change Advisory Board (CAB)

A group of representatives from across the org who meet regularly (often weekly) to **review proposed changes**.

| Change Type | What it is |
|-------------|-----------|
| **Standard Change** | **Pre-approved**, low risk — no CAB review needed |
| **Normal Change** | Non-routine — **requires CAB review** |
| **Emergency Change** | Urgent — expedited approval, documented **after the fact** |

### Key Roles

| Role | Responsibility |
|------|---------------|
| **Change Owner / Requestor** | Submits the request, monitors, documents, and is **held responsible** for the change |
| **Technical Stakeholders** | Engineers/admins who **implement** the change |
| **Business Stakeholders** | Business users **dependent on** the system being changed |
| **End-User Stakeholders** | Customers or employees who **use the application** |

**SOP** = documented **step-by-step procedure** for executing the change.

> 🔑 **Standard vs Normal vs Emergency:** Standard = pre-approved, just do it. Normal = needs CAB approval. Emergency = do it now, document later.

> 🔑 **Change owner ≠ implementer.** The owner requests and is accountable. The technical stakeholders actually do the work.

## 5. Impact analysis 
- Should we done prior to the change 
- what is it gonna break when things go wrong and what is the impact of it 

1. Technical
- covers dorect affect on systems 

2. operational 
- day to day business pocess

3. Security impact
- Covers any temporary weakening securotu congrols 

4. Financial impact
- Monteory losses of anything breaks becaue of this chanege

- Dependecny mapping - mostly things are depended on things in our aplication and change to any of these layers can cause catastrophica failures

1. fucntional testing. - Verfies the changedoes what ot is suppsoed to dp

2. regression testing. - Change has not broken anything that has vroken 

3. Performance testing - tests the performnace of sytem after chahne 

4. Secrity testing - checks the change does not introduc new vulns 

5. UAT - real end users can accomplish the task with new change 