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

## 4. Investogation
- Phase where we figure out what has happened 

1. Digital forensics
- Collection, analysis and reportiong of digital evidence in a way that is technicall sound and legally defensible 

2. chain of custody 
- Talks anout who hadled the evidnce, how they handled it and what was done with the evidence 

3. E-discovery
- Electronic disocvery, and t is the process o collecting storing and priduycing eleteronic devices that are evidence 

4. Preservation 
- Ensiure the evidence is not being tampered 
