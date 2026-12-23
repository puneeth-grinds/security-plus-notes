# Security+ SY0-801 Notes

![exam](https://img.shields.io/badge/CompTIA-SY0--801-1b8a9a?style=flat-square)
![format](https://img.shields.io/badge/format-markdown-2ea44f?style=flat-square)
![status](https://img.shields.io/badge/status-still%20writing-f4a261?style=flat-square)

Notes for the CompTIA Security+ exam, built around one idea: most questions aren't hard because you don't know the terms. They're hard because two terms look alike and the question gives you a single clue to tell them apart.

So these notes are written to teach the difference, not just the definition. Wherever two concepts get confused, they sit in the same table, and every section ends with the kind of wording that points to the right answer.

## Where the marks are

```mermaid
pie showData title SY0-801 exam weight by domain
    "1 General Security Concepts" : 12
    "2 Threats, Vulnerabilities and Mitigations" : 22
    "3 Security Architecture" : 18
    "4 Security Operations" : 28
    "5 Program Management and Oversight" : 20
```

Domain 4 is the biggest slice, and all five domains are now covered. See the gaps at the bottom.

## The look-alike list

This is the part I'd read first. Each row is a pair that costs marks, with the clue that separates them.

| If the question says... | It's this | Not this |
|---|---|---|
| Precomputed hash tables, or two users with the same password and different hashes | Salting | Key stretching (that one slows each guess) |
| One password tried across thousands of accounts | Password spraying | Brute force (many passwords, one account) |
| Leaked credentials from another breach | Credential stuffing | Password spraying |
| The payload sits in a link the victim clicks | Reflected XSS | Stored XSS (payload sits in the database) |
| A logged-in user's browser sends a forged request | CSRF | SSRF (the server is tricked, not the browser) |
| Local file contents come back through an XML parser | XXE | XML bomb (a tiny file that expands and exhausts resources) |
| Standard user becomes admin | Vertical escalation | Horizontal (same level, another account) |
| Memory marked non-executable | DEP | ASLR (randomizes where things sit in memory) |
| An unauthorized access point set up by anyone | Rogue AP | Evil twin (copies a real network's name to lure people) |
| Authorization, not authentication | OAuth | SAML (federated sign-in) |
| Maximum acceptable data loss, measured in time | RPO | RTO (maximum acceptable downtime) |
| Full backup plus every backup since | Incremental restore | Differential (full plus only the latest) |
| Malware arrives through a trusted vendor's update | Supply chain attack | Drive-by download or watering hole |
| Changes its disguise each infection, same code underneath | Polymorphic | Metamorphic (rewrites its own code) |

### Example: password attacks

The same idea as a flow. Find the clue in the question and follow it.

```mermaid
flowchart TD
    Q[Password attack question] --> C{What is the clue?}
    C -->|One account, every combination| A1[Brute force]
    C -->|Wordlist of likely passwords| A2[Dictionary]
    C -->|Wordlist plus mutation rules| A3[Hybrid]
    C -->|Precomputed hash lookup| A4[Rainbow table]
    C -->|Few passwords, thousands of accounts| A5[Password spraying]
    C -->|Credentials from another breach| A6[Credential stuffing]
```

## If you only have ten minutes

Read the look-alike list above, then the 🔑 lines in `domain-2-application-attacks.md` and `domain-3-recovery-resilience.md`. Those two files hold most of the pairs.

## The files

Named by exam domain.

| Domain | Files |
|---|---|
| 1. General Security Concepts | `domain-1-general-concepts`, `domain-1-cryptography`, `domain-1-4-asset-change-management` |
| 2. Threats, Vulnerabilities and Mitigations | `domain-2-threat-actors`, `domain-2-attack-vectors`, `domain-2-social-engineering`, `domain-2-malware`, `domain-2-vulnerabilities`, `domain-2-network-attacks`, `domain-2-application-attacks`, `domain-2-indicators-of-compromise`, `domain-2-ai-security`, `domain-2-4-hardening`, `domain-2-data-protection` |
| 3. Security Architecture | `domain-3-security-architecture`, `domain-3-security-infrastructure`, `domain-3-recovery-resilience` |
| 4. Security Operations | `domain-4-identity-access-management`, `domain-4-network-defenses`, `domain-4-vulnerability-management`, `domain-4-alerting-monitoring`, `domain-4-incident-response`, `domain-4-digital-forensics`, `domain-4-automation-orchestration` |
| 5. Program Management and Oversight | `domain-5-risk-management`, `domain-5-third-party-vendor`, `domain-5-governance-compliance`, `domain-5-audits-assessments`, `domain-5-security-awareness` |

All are `.md` files.

## How a section is built

1. A short definition.
2. One table, usually types or preventions.
3. A 🔑 line with the one thing to remember.
4. An exam tip, written as the phrase you'd see in a question.

## Gaps

- Domain 2 has no section on mitigations yet.

## About the facts

While cleaning up my original notes I fixed a few mistakes, for example SYN floods abuse the TCP handshake, and the broken protocols are SSL 2.0 and 3.0. If something still looks wrong to you, it probably is.
