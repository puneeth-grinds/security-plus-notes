# Domain 4 - Digital Forensics

The process of **gathering, analyzing and reporting evidence** in a way that is **technically sound and legally defensible**.

## 1. Digital Evidence

**Digital evidence** is **any information of value that is stored or transmitted in digital form**.

| Item | What it is |
|---|---|
| **Chain of custody** | A **documented record** of the evidence's **seizure, custody, transfer, analysis and disposition**, from the **moment it is collected** until it is **presented in court or returned to the owner** |
| **Evidence preservation** | **Protecting the original state of the evidence** so that **nothing changes between collection and analysis** |
| **Write blocker** | Used for preservation. It **ensures no write operations happen to the evidence** |
| **E-discovery** | **Electronic discovery**: **collecting electronic data as evidence** for legal matters, without it being tampered with |
| **Legal hold** | **Instructs IT and employees to stop deleting, modifying or tampering with** data that may be relevant to the case |

🔑 Chain of custody = **who touched it**. Preservation and write blockers = **keep it unchanged**. Legal hold = **do not delete anything**.

> **Exam tip:** "Connect a seized drive to the analysis machine without altering it" points to a write blocker. "Employees must stop deleting emails because of a lawsuit" points to a legal hold. "Track every person who handled the evidence" points to chain of custody.

## 2. User Activity Logs

Records that answer the most important forensic question: **who did what, when and where**.

| Log | What it records |
|---|---|
| **Access logs** | **Who attempted to access a resource** and whether it was **allowed or denied** |
| **Accounting logs** | **What users actually did** and **how long the session lasted** |
| **Logical activity logs** | A user's **digital activity** within the system |
| **Physical activity logs** | A person's **activity in the real world**, such as **badge and door access** |
| **Authentication logs** | Records of **authenticating or identifying a person**, logging **both allowed and denied** attempts |
| **Audit logs** | **Privileged actions that affect the security posture** |

🔑 Authentication = **who proved who they are**. Access = **who tried to reach a resource**. Accounting = **what they did and for how long**. Audit = **privileged changes to security**.

> **Exam tip:** "Show how long a user stayed connected and what they did" points to accounting logs. "Show who changed a firewall rule" points to audit logs. "Show failed login attempts" points to authentication logs. "Show who entered the server room" points to physical activity logs.

## 3. System logs
- Records provided by th sysetsm tehmseklves  
- USer logs says who ddi what whiule the systenm logs talk abouyt what was happening in th system when a user was performing a certain activity 

1. Device Logs
- Produced by network and infrastrcuture devices like switches, routers etc.

2. Server logs 
- Produced by the operating system running on a server 

3. Application logs 
- Produced by application which are running above the OS

4. Ednpoint logs
- Endpopint debices like laptops etc.

