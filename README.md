<div align="center">

```text
 ____  _____ ____ _   _ ____  ___ _______   __  _
/ ___|| ____/ ___| | | |  _ \|_ _|_   _\ \ / / | |
\___ \|  _|| |   | | | | |_) || |  | |  \ V /  | |
 ___) | |__| |___| |_| |  _ < | |  | |   | |   |_|
|____/|_____\____|\___/|_| \_\___| |_|   |_|   (_)

            F I E L D   N O T E S   //   S Y 0 - 7 0 1
```

![Exam](https://img.shields.io/badge/CompTIA-Security%2B%20SY0--701-red?style=for-the-badge)
![TLP](https://img.shields.io/badge/TLP-GREEN-2ea44f?style=for-the-badge)
![Status](https://img.shields.io/badge/status-actively%20hunting-orange?style=for-the-badge)
![Format](https://img.shields.io/badge/format-lean%20markdown-blue?style=for-the-badge)

**Know the attack. Know the control. Know why the other three answers are wrong.**

</div>

---

## `> boot sequence`

```console
$ ./load_notes --target SY0-701 --mode exam-ready
[ OK ] raw notes ingested
[ OK ] typos neutralized
[ OK ] factual errors quarantined and corrected
[ OK ] exam tips attached to every section
[WARN] weak spots detected, see THREAT BOARD below
[ OK ] ready for engagement
```

---

## 🎯 Threat Model of This Repo

| Asset | Threat | Control |
|---|---|---|
| **Understanding** | Memorizing terms without knowing when to use them | Scenario-style exam tips on every section |
| **Accuracy** | Wrong facts quietly surviving in notes | Raw-note errors corrected and flagged (e.g. SYN flood uses the TCP handshake, not TLS) |
| **Time** | Walls of text before exam day | One table per concept, no duplicate tables |
| **Retention** | Forgetting weak spots | Quiz rounds with a tracked list of recurring misses |

---

## 🛡️ Defense in Depth: How Every Note Is Built

```text
 ┌──────────────────────────────────────────────┐
 │ LAYER 1  Raw notes (messy, typo-rich)         │
 │  ┌────────────────────────────────────────┐   │
 │  │ LAYER 2  Fact-check + typo sanitization │   │
 │  │  ┌──────────────────────────────────┐   │   │
 │  │  │ LAYER 3  Lean tables + 🔑 callouts │   │   │
 │  │  │  ┌────────────────────────────┐   │   │   │
 │  │  │  │ CORE  Scenario exam tip    │   │   │   │
 │  │  │  └────────────────────────────┘   │   │   │
 │  │  └──────────────────────────────────┘   │   │
 │  └────────────────────────────────────────┘   │
 └──────────────────────────────────────────────┘
```

---

## ⛓️ Study Kill Chain

The attacker's playbook, repurposed for the exam.

| Stage | Study move |
|---|---|
| **1. Reconnaissance** | Skim the domain table below and find the gaps |
| **2. Weaponization** | Turn raw notes into lean notes with tables and 🔑 lines |
| **3. Delivery** | Read one section at a time, never a whole file |
| **4. Exploitation** | Take a scenario quiz round and find what breaks |
| **5. Installation** | Fix each miss with a one-line rule of thumb |
| **6. Command & Control** | Re-read the weak-spots board before every session |
| **7. Actions on Objectives** | Pass SY0-701 |

---

## 🗂️ SOC Dashboard: Coverage by Domain

| Domain | Exam weight | Status | Files |
|---|---|---|---|
| **1. General Security Concepts** | 12% | 🟢 core covered | concepts, cryptography, asset and change mgmt |
| **2. Threats, Vulnerabilities, Mitigations** | 22% | 🟡 still growing | actors, vectors, social engineering, malware, vulnerabilities, network attacks, application attacks, IoCs, data protection |
| **3. Security Architecture** | 18% | 🟢 core covered | architecture, infrastructure, recovery and resilience |
| **4. Security Operations** | 28% | 🟡 in progress | identity and access management |
| **5. Program Management and Oversight** | 20% | 🟢 core covered | risk, third-party vendor, governance, audits |

### Files

| Domain | File | Covers |
|---|---|---|
| **1** | `domain-1-general-concepts.md` | Core principles |
| **1** | `domain-1-cryptography.md` | Cryptography, 13 sections |
| **1** | `domain-1-4-asset-change-management.md` | Asset and change management |
| **2** | `domain-2-threat-actors.md` | Who attacks and why |
| **2** | `domain-2-attack-vectors.md` | How they get in |
| **2** | `domain-2-social-engineering.md` | Attacks on people |
| **2** | `domain-2-malware.md` | Malware types and behavior |
| **2** | `domain-2-vulnerabilities.md` | 11 classes, from legacy systems to LLMs |
| **2** | `domain-2-network-attacks.md` | DDoS, spoofing, on-path, DNS, downgrade, rogue devices |
| **2** | `domain-2-application-attacks.md` | Injection, XSS, overflow, replay, forgery, skimming, 12 sections |
| **2** | `domain-2-indicators-of-compromise.md` | Hashes, network, processes, files, logs, strings |
| **2** | `domain-2-data-protection.md` | Data at rest, in transit and in use |
| **3** | `domain-3-security-architecture.md` | Cloud, IaC, OT, segmentation |
| **3** | `domain-3-security-infrastructure.md` | Zero trust, VPN, SSE, failure modes |
| **3** | `domain-3-recovery-resilience.md` | RAID, backups, RTO/RPO, DR and BC |
| **4** | `domain-4-identity-access-management.md` | Authentication, federation, access models, passwords |
| **5** | `domain-5-risk-management.md` | Risk analysis and response |
| **5** | `domain-5-third-party-vendor.md` | Vendor and supply chain risk |
| **5** | `domain-5-governance-compliance.md` | Governance and compliance |
| **5** | `domain-5-audits-assessments.md` | Audits, recon, frameworks, testing |

---

## 🚨 Threat Board: Known Weak Spots

| Threat level | Mix-up | The fix |
|---|---|---|
| 🔴 **HIGH** | **Salting vs key stretching** | Salting defeats rainbow tables and makes identical passwords hash differently. Key stretching makes each guess slow |
| 🔴 **HIGH** | **Incremental vs differential restore** | Incremental needs the full backup plus **every** incremental. Differential needs the full backup plus the **latest** differential |
| 🟠 **MEDIUM** | **Supply chain vs drive-by vs watering hole** | Malware arriving through a trusted vendor's update is supply chain |
| 🟠 **MEDIUM** | **Polymorphic vs metamorphic** | Polymorphic changes its disguise. Metamorphic rewrites its code |
| 🟡 **LOW** | **Kill Chain order** | Recon → Weaponization → Delivery → Exploitation → Installation → C2 → Actions on Objectives |

---

## 📈 Quiz Telemetry

```text
Round  Score   Signal
  1     50%  ██████████░░░░░░░░░░
  2     70%  ██████████████░░░░░░
  3     90%  ██████████████████░░
  4   97.5%  ████████████████████
  5     85%  █████████████████░░░
  6   82.5%  █████████████████░░░
  7     90%  ██████████████████░░
  8     90%  ██████████████████░░
  9     95%  ███████████████████░
 10     83%  █████████████████░░░
 11    100%  ████████████████████
 12     90%  ██████████████████░░
 13     85%  █████████████████░░░
 14     75%  ███████████████░░░░░
```

**Protocol:** exam-level scenarios with a "BEST" answer to pick, one question at a time, answers shuffled A to D, a few "choose TWO" questions, and a rule of thumb for every miss.

---

## 🧭 Field Legend

| Marker | Meaning |
|---|---|
| 🔑 | **Key point.** If you remember one line from the section, make it this one |
| `> Exam tip` | The scenario phrase that points to the right answer |
| Comparison tables | Look-alike concepts side by side, built for the pairs that get confused |

---

## 🔐 The CIA Triad of These Notes

- **Confidentiality:** study material only. No real credentials, no real targets.
- **Integrity:** facts are checked, and raw-note errors are corrected, never copied through.
- **Availability:** plain Markdown, readable anywhere, no tooling required.

<div align="center">

`$ echo "Defend. Detect. Pass." && exit 0`

</div>