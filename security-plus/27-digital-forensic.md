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

## 3. System Logs

**Records produced by the systems themselves.** User logs say **who did what**; system logs say **what was happening in the system while the user performed that activity**.

| Log | Where it comes from |
|---|---|
| **Device logs** | **Network and infrastructure devices** such as **switches and routers** |
| **Server logs** | The **operating system running on a server** |
| **Application logs** | **Applications running on top of the OS** |
| **Endpoint logs** | **Endpoint devices** such as **laptops** |

🔑 User logs = **the person's actions**. System logs = **the machine's side of the story**. Together they let you **reconstruct an incident**.

> **Exam tip:** "Router or switch events during the attack" points to device logs. "OS events on the server" points to server logs. "Errors and requests inside the web app" points to application logs. "Activity on an employee's laptop" points to endpoint logs.

## 4. Network and Metadata Logs

Records that describe **what is happening on the network**, **between systems and people**.

| Log | What it records |
|---|---|
| **Network logs** | Produced by the **network security and routing devices** on the enterprise network |
| **Firewall logs** | **Every allow or deny** of packets or requests coming in |
| **Router logs** | **Routing changes** |
| **Communication logs** | **Human-to-human and system-to-human communication** |
| **Instant messaging logs** | **Messages sent through tools** such as **Teams and Slack** |
| **VoIP logs** | **Voice over IP** activity in tools such as **Teams** |

### Metadata

**Metadata** is **information that describes a piece of data without containing its actual contents**.

🔑 Logs show **what happened on the network**. **Metadata** shows **details about the data** (such as who, when and how big) **without the content itself**.

> **Exam tip:** "Show which packets the firewall denied" points to firewall logs. "Show that a route was changed" points to router logs. "Show who messaged whom and when, without reading the messages" points to metadata. "Review chat activity on Slack or Teams" points to instant messaging logs.

## 5. File and Log Integrity

**Proving that a file used as evidence has not been tampered with or altered.**

| Method | How it works |
|---|---|
| **Cryptographic hashing** | A **one-way** function that **cannot be reversed**. A file goes in and a **fixed-length hash** comes out. **Regenerating the same hash later proves nothing changed**, because even the **slightest change produces a significantly different hash**. Example: **MD5** (**128-bit**) |
| **Digital signature** | Proves **integrity** and also **authenticity and non-repudiation** |
| **Integrity monitoring** | **Continuous, automated watching** of the **integrity of system logs, files** and so on |

🔑 Hash = **same hash, same file**. Digital signature = hash **plus who signed it**. Integrity monitoring = **hashing done automatically and continuously**.

> **Exam tip:** "Prove a forensic image was not modified since collection" points to hashing. "Prove who created or approved the file and that they cannot deny it" points to a digital signature. "Alert when a critical system file changes" points to integrity monitoring.

## 6. Log-Parsing Techniques

**Extracting the meaningful events from the noise of logs.**

| Technique | How it works |
|---|---|
| **Command-line tools** | Tools such as **grep** and **awk** pull the needed entries from logs. **awk** is a **programming language for processing structured text** |
| **Regular expressions (regex)** | **Pattern-matching syntax** that describes complex text, used to **find critical patterns in seconds** |
| **SIEM queries** | **Query the SIEM** to get the needed logs. Know **SPL** (**Splunk Search Processing Language**) and **KQL** (**Kusto Query Language**) |
| **Dedicated log analysis platforms** | Tools that **parse and index logs at scale** to surface the meaningful ones |

🔑 **grep** = search for text. **awk** = process and structure text. **Regex** = describe the pattern. **SPL** = Splunk. **KQL** = Microsoft (Sentinel).

> **Exam tip:** "Quickly search a large log file for failed logins from the command line" points to grep. "Match any IP address pattern across logs" points to regular expressions. "Splunk query language" points to SPL. "Kusto query language" points to KQL.

## 7. Other Data Sources

| Source | What it provides |
|---|---|
| **Vulnerability scans** | Scan for vulnerabilities and **provide a report** |
| **Automated reports** | **Scheduled outputs** that give **summaries, trends** and so on |
| **NetFlow and IPFIX** | **NetFlow** was developed by **Cisco**. **IPFIX** (IP Flow Information Export) is its **successor**. Both contain **metadata about the network traffic moving through** |
| **Surveillance footage** | **Physical security cameras**, used for **physical security** |
| **Security tools** | Tools such as **EDR** |
| **Dashboards** | A **visual representation of the current state of the security posture** |
| **Packet capture** | A **bit-by-bit recording of packet flow** on the network |

🔑 Flow data (NetFlow, IPFIX) = **metadata only**. Packet capture = **the full content**, bit by bit. Surveillance footage = **the physical-world evidence**.

> **Exam tip:** "See who talked to whom without storing full packets" points to NetFlow or IPFIX. "Reconstruct exactly what was sent over the wire" points to packet capture. "Confirm who physically entered the data center" points to surveillance footage.

## 8. System Image

A **forensically captured state of a system at a specific moment in time**.

| Type | What it is |
|---|---|
| **Memory dump** | A **complete snapshot of the contents of a system's volatile memory** at a given point in time |
| **Bit-level copy** | A **forensic image taken bit by bit** |
| **Snapshot** | An **image capture of a VM or volume** at a point in time |

🔑 Memory dump = **RAM** (volatile, lost on power off). Bit-level copy = **the whole disk, exactly**. Snapshot = **a VM or volume at one moment**.

> **Exam tip:** "Capture running processes and encryption keys before shutting the machine down" points to a memory dump. "Create an exact forensic copy of a suspect drive" points to a bit-level copy. "Freeze the state of a compromised virtual machine" points to a snapshot.

## 9. Forensic Stakeholders

| Stakeholder | When they are involved |
|---|---|
| **Human Resources (HR)** | When the **investigation involves an employee** |
| **Accounts (Finance)** | When the matter is **related to finance or money** |
| **Legal** | **In-house general counsel** and any **outside law firms retained** for the matter |

🔑 Employee involved = **HR**. Money involved = **Finance**. Evidence handling, lawsuits or regulators = **Legal**.

> **Exam tip:** "Suspected insider stealing data" points to involving HR. "Suspected payment fraud" points to involving Finance. "Evidence may be used in court" points to involving Legal.