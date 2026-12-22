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
- the proactive search for malicious actriviuty that slipped through automated tools 
- attackers use living of the land and try staying quite 

1. Hypotesis driven invbestigatiob 
- A speciufic, testable statement about how an attacker might be operating inside your system 

2. Threat intilligence 
- The body of knowledge aboutr who is attacking, what tactices, techniques and procedures are being used and what indicator of compro mise they moght leave behind 
