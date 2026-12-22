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
- Record that answers the most important question; that is who did what when and where 

1. Access logs - who attwempted to access the logs and whether it was allow or deny
2. Accountinf logs - What the users actuallu did and how long the session lasted etc.
3. Logical activity logs - Digital activity with the system from a user 
4. Phgysical activity logs - When a person or user is being trraxcked with his activitt in real world 
5. Authentication logs - Logs the record to autheticate/idenitfy a person and it logs both the allow or deny 
6. Audit logs - Record the privilige action that affect the security posture 