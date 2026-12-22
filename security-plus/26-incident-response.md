# Domain 4 - Incident Response

The **structured process an organization follows when something goes wrong with security**.

## 1. Preparation

The phase that **makes the security team ready for a cyber attack or threat**.

| Item | What it is |
|---|---|
| **Training** | **Formal instruction** that prepares responders for their **duties during an incident**. Covers **technical and procedural** training and **extends to non-technical teams** |
| **Testing** | The **broad practice of validating that the incident response capability actually works** |
| **Tabletop exercise** | A **discussion-based walkthrough** of how the team would approach an incident. **Theoretical**, not hands-on |
| **Simulation** | **Not a real threat**, but a **hands-on exercise**, more realistic than a tabletop |
| **Playbook** | A **written, step-by-step procedure** for handling a **specific type of incident** |

### Incident response team roles

| Role | What they do |
|---|---|
| **Incident commander** | **In charge of the response**. **Communicates with stakeholders** and **leads the analysts** |
| **Analysts** | **Investigate the situation** and work on resolving it, **taking direction from the incident commander** |
| **Stakeholders** | **Everyone outside the core technical cyber team** |

🔑 Tabletop = **talk it through**. Simulation = **do it hands-on**. A playbook is the **written steps for one incident type**.

> **Exam tip:** "Walk through a ransomware scenario in a conference room" points to a tabletop exercise. "Run a hands-on mock attack with no real threat" points to a simulation. "Step-by-step procedure for a phishing incident" points to a playbook.

## 2. Identification

The **moment an event becomes an incident** and the **formal incident response process begins**.

| Source | What it is |
|---|---|
| **Detection** | The **technical discovery of suspicious activity** by **monitoring tools** |
| **Internal advisory** | **One part of the organization alerts the security team** that something is wrong |
| **External advisory** | **A source outside the organization reports** that a problem is **coming your way** |

🔑 Detection = **tools found it**. Internal advisory = **a colleague reported it**. External advisory = **an outside party warned you**.

> **Exam tip:** "The SIEM raises an alert on unusual logins" points to detection. "An employee reports a suspicious email to the SOC" points to an internal advisory. "A vendor or government agency warns of an attack targeting your industry" points to an external advisory.

## 3. Threat Hunting

The **proactive search for malicious activity that slipped past automated tools**. Attackers use **living off the land** techniques and **try to stay quiet**.

| Approach | What it is |
|---|---|
| **Hypothesis-driven investigation** | A **specific, testable statement** about **how an attacker might be operating inside your systems** |
| **Threat intelligence** | The **body of knowledge about who is attacking**, **which tactics, techniques and procedures (TTPs)** they use and **which indicators of compromise (IoCs)** they might leave behind |

🔑 Threat hunting is **proactive**: you **go looking** without waiting for an alert. The **hypothesis** gives the hunt a direction, and **threat intelligence** is where the hypothesis comes from.

> **Exam tip:** "Analysts search for hidden attackers without any alert firing" points to threat hunting. "Assume attackers are using PowerShell for lateral movement and test that theory" points to a hypothesis-driven investigation. "Use known TTPs and IoCs of a threat group to guide the search" points to threat intelligence.

## 4. Investigation

The phase where we **figure out what happened**.

| Item | What it is |
|---|---|
| **Digital forensics** | **Collection, analysis and reporting of digital evidence** in a way that is **technically sound and legally defensible** |
| **Chain of custody** | The record of **who handled the evidence, how they handled it and what was done with it** |
| **E-discovery** | **Electronic discovery**: the process of **collecting, storing and producing electronic data that serves as evidence** |
| **Preservation** | Ensuring the **evidence is not tampered with** |

🔑 Forensics = **find and analyze**. Chain of custody = **prove who touched it**. Preservation = **keep it unchanged**. A broken chain of custody can make evidence **inadmissible**.

> **Exam tip:** "Document every person who handled the hard drive" points to chain of custody. "Produce emails requested in a legal case" points to e-discovery. "Make a forensic copy so the original is not altered" points to preservation.

## 5. Containment

**Stops the bleeding** once the attack is confirmed.

| Method | What it does |
|---|---|
| **Quarantine** | Moves something into a **controlled holding state** to **prevent harm to the environment**, **without destroying it** |
| **Isolation** | **Cuts the system off from the rest of the network** so it **cannot communicate with other systems** |

🔑 Quarantine = **hold it safely** (such as a malicious file). Isolation = **disconnect the system** from the network. Neither destroys the evidence.

> **Exam tip:** "Move a suspicious file to a holding area for analysis" points to quarantine. "Disconnect an infected server from the network to stop lateral movement" points to isolation.

## 6. Eradication and Recovery

**Eradication** asks "**is the threat gone?**" **Recovery** asks "**is the system back and functioning?**"

| Eradication task | What it means |
|---|---|
| **Malware eradication** | **Removing all malware code from every system it touched** |
| **Vulnerabilities** | Attackers get in through weaknesses, so confirm that **the known vulnerabilities are closed** |
| **Credentials** | **Rotate credentials** to eradicate the threat |

**Recovery** is **getting applications and the business back up and running** after a security incident.

🔑 Eradication = **remove the threat** (malware, the hole they came through, stolen credentials). Recovery = **restore normal operations**. Eradication comes **before** recovery.

> **Exam tip:** "Reset passwords that the attacker may have stolen" points to credential rotation under eradication. "Confirm the exploited vulnerability is patched before bringing the server back" points to vulnerability eradication. "Restore services from clean backups" points to recovery.

## 7. Notification and Reporting

The phase where **external parties are informed about what happened**.

| Party | What they need |
|---|---|
| **Stakeholders** | People **inside and immediately around the organization** who have an **interest in the incident** |
| **Customers** | When the incident becomes **public**, customers need to know **whether their data was compromised** and **what they should do** |
| **Law enforcement** | **Serious cyber incidents** need to **involve law enforcement** |
| **Mandatory and regulatory reporting** | The organization must **file the required regulatory and compliance reports** showing it is following the rules, and **notify supervisory authorities within the required time frame** |

🔑 Regulatory reporting is **time-bound**. Missing the deadline can be a **compliance violation** on its own.

> **Exam tip:** "Customer personal data was exposed, so notify the affected users" points to customer notification. "Notify the regulator within the legally required window" points to mandatory regulatory reporting. "Ransomware attack on critical infrastructure" points to involving law enforcement.

## 8. Post-Incident Activity

The threat has been **eradicated**, **recovery is done** and **notifications have gone out**. Now we **pick up the lessons learned and apply them** to improve.

| Item | What it is |
|---|---|
| **Lessons learned** | A **structured meeting** where responders **review the event from first to last** to see **what went well and what needs to improve** |
| **Root cause analysis (RCA)** | A **structured investigation into why the incident occurred in the first place** |
| **Post-incident report** | A **formal, detailed written record** of the incident |

🔑 Lessons learned = **what we should do better**. RCA = **why it happened**. The report = **the permanent record**.

> **Exam tip:** "Meeting after the incident to review what worked and what did not" points to lessons learned. "Determine how the attacker got in originally" points to root cause analysis. "Formal document kept for the record" points to the post-incident report.