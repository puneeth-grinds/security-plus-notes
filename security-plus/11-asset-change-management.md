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

---

## 5. Impact Analysis

Done **prior to the change** — what breaks when things go wrong and what is the impact?

### Impact Categories

| Category | What it covers |
|----------|---------------|
| **Technical** | Direct effect on **systems** |
| **Operational** | Effect on **day-to-day business processes** |
| **Security** | Any temporary **weakening of security controls** |
| **Financial** | Monetary losses if anything **breaks** because of the change |

**Dependency Mapping** = identifying what depends on what — a change to any layer can cause **cascading failures**.

### Testing After Change

| Test Type | What it verifies |
|-----------|-----------------|
| **Functional Testing** | The change does **what it's supposed to do** |
| **Regression Testing** | The change has **not broken anything** that was already working |
| **Performance Testing** | System **performance** is acceptable after the change |
| **Security Testing** | The change does **not introduce new vulnerabilities** |
| **UAT (User Acceptance Testing)** | Real **end users** can accomplish their tasks with the new change |

> 🔑 **Impact analysis comes BEFORE the change. Testing comes AFTER.** Both are required in change management.

> 🔑 **Regression testing is the exam favorite.** It answers: "did the change break something that used to work?"

## 6. Deploying changes 
- Actual execution stage of change management 
1. Backout planning 
 - Rollback plan - for reverting the change if it fails via snapshot or redeploying prev container image etc.

2. Fail forward straterg 
- instead of reverting we can fix the problem by redeploying with the right change 

3. Maitainence window
- Plan changes are implemented in the time where the hours of usage is less 

4. downtime 
 - System or servive down during the deployment 

- Rolling deployment - few servers at. atime 
- Bluegreen deplyment-  new env with change appplied while we keep a backupof old server t tak the traffic if somethign gores down 
- Canary deployment - Direct smal percentagr os users to new change and fradually increase the count 

## 7. Technical Implications 
1. Allow lost and dey list
 - Specifies entite that are explicitly prohitbited from accesses and we ahve allow list for keaving entiteing in, usualy in firewall 

2. Restricted activities
- Some opeartions are flagged a restrited becayse oftheir potential impact on system health , security or compliance 

3. Service restart 
- Require restarting system services to take affect 

4. Application restart
- Higher level that a service restart where we restart the appplication only

5. Legacy applications 
- An older piece of software riunning in a production network and replacing them can be critical 

6. Dependencies
- Realtionship between systems, change to ibne thing can change other thing or make em fail 