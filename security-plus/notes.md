# Security+ SY0-801: Weak Topics Focus

## 1. Model Inversion

| Attack | When | Goal | Example |
|---|---|---|---|
| **Model inversion** | After deployment (queries) | Recover private training data from outputs | Rebuild a patient record or face from confidence scores |
| Evasion | After deployment (input) | Fool the model into a wrong decision | Sticker on a stop sign |
| Data poisoning | During training | Corrupt what the model learns | Mislabeled samples in retraining |
| Model extraction | After deployment (queries) | Copy the model's behavior | Millions of API queries to clone it |
| Prompt injection | After deployment (prompt) | Make an LLM follow attacker instructions | Hidden text on a web page |

🔑 Inversion attacks **confidentiality of the training data**. Mitigate by returning labels instead of confidence scores, limiting queries, and using differential privacy.

> **Exam tip:** "Reconstruct or recover training data from model outputs" = inversion.

## 2. Evasion (Adversarial Examples)

- A crafted input, often with tiny noise a human can't see, makes a trained model misclassify.
- Happens at **inference time**. The model itself is not changed.
- Physical versions: adversarial patch, printed glasses, a sticker on a sign.
- Mitigations: adversarial training, input validation and sanitization, ensembles, monitoring.

🔑 Evasion changes the **input**. Poisoning changes the **training data**. Inversion extracts **training data**.

> **Exam tip:** "Stop sign sticker", "imperceptible noise", "fooled the classifier" = evasion, not inversion.

## 3. Order of Volatility (assumed to be what "order of sensitivity" meant)

| Collect | Source |
|---|---|
| 1st | CPU cache and registers |
| 2nd | RAM, running processes, network connections, ARP table |
| 3rd | Swap or page file, temporary files |
| 4th | Disk contents |
| 5th | Backups, archived and remote logs |

🔑 Most volatile first. If a system is still running, isolate it from the network and do not power it off.

> **Exam tip:** "What do you collect first?" is RAM, unless CPU registers or cache is an option.

## 4. Zero Trust Architecture

🔑 Never trust, always verify. Assume breach. Every request is authenticated, authorized and checked continuously, whatever the network location.

| Plane | Component | Job |
|---|---|---|
| Control | **Policy engine** | Decides: grant, deny or revoke |
| Control | **Policy administrator** | Sets up or tears down the connection path after the decision |
| Data | **Policy enforcement point (PEP)** | Sits in the path and allows or blocks traffic |
| Data | **Subject / system** | The user or device asking for access |
| Data | **Implicit trust zone** | Area behind the PEP where traffic is trusted after it passes |

- Principles: least privilege, microsegmentation, continuous verification, device posture checks, MFA.
- Policy engine uses signals such as identity, device health, location, time and behavior.

> **Exam tip:** Engine decides, administrator configures, PEP enforces. Control plane = decisions, data plane = traffic.

## 5. SPF, DKIM and DMARC

**The big picture:** SPF and DKIM each prove one thing. DMARC ties them to the From address people actually see, and says what to do when they fail.

| | SPF | DKIM | DMARC |
|---|---|---|---|
| Proves | The sending **server IP** is authorized | The message was **signed** by the domain and not altered | Results **align** with the visible From domain, plus policy and reports |
| How | DNS TXT lists allowed IPs | Private key signs headers and body, public key in DNS | DNS TXT at `_dmarc.domain` |
| Checks domain | Envelope sender (MAIL FROM, Return-Path) | `d=` domain in the signature | Header From (what the user sees) |
| Survives forwarding | **No** (forwarder's IP is not listed) | **Yes** (if the message is unchanged) | Passes if either SPF or DKIM passes **and aligns** |
| Breaks when | Mail is forwarded | A mailing list edits the body or subject | Neither passes with alignment |

**SPF record**
- Example: `v=spf1 ip4:203.0.113.0/24 include:_spf.mail.com -all`
- `-all` hard fail (reject). `~all` softfail (accept but mark). `?all` neutral.

**DKIM**
- Sending server signs. Receiver fetches the public key from `selector._domainkey.domain` in DNS and verifies.
- Gives integrity and domain authenticity. It does not encrypt.

**DMARC**
- Example: `v=DMARC1; p=reject; rua=mailto:dmarc@example.com`
- Policy `p=`:
  - `none`: monitor only, send reports
  - `quarantine`: send to spam
  - `reject`: block
- Reports: `rua` = aggregate reports, `ruf` = forensic reports.
- **Alignment:** the domain that passed SPF or DKIM must match the From domain.
- Passes if **either** SPF or DKIM passes with alignment.

🔑 Rollout path: SPF + DKIM first, then DMARC `p=none` to watch, then `quarantine`, then `reject`. BIMI (brand logo in the inbox) requires DMARC enforcement.

**How to pick the answer**
- "Is this IP allowed to send for the domain?" = SPF
- "Is the message signed and unchanged?" = DKIM
- "Tell receivers to reject failures and send me reports" = DMARC
- "Stops spoofing of the visible From address" = DMARC

> **Exam tip:** DMARC does not replace SPF and DKIM. It builds on them and adds policy and reporting. SPF fails on forwarding, DKIM fails when content is modified.

## 6. RADIUS Server

- **Remote Authentication Dial-In User Service**: a centralized AAA protocol (authentication, authorization, accounting) for network access.
- Used for Wi-Fi (WPA2/WPA3-Enterprise), VPN, and 802.1X switch ports.

| Role | Who |
|---|---|
| Supplicant | The user's device |
| Authenticator / RADIUS client | The switch, access point or VPN gateway (the NAS) |
| Authentication server | The RADIUS server (often backed by Active Directory or LDAP) |

- Flow: supplicant connects, the NAS passes credentials via EAP to the RADIUS server, the server returns accept or reject (and can assign a VLAN), and accounting records are logged.
- Ports: **UDP 1812** (authentication) and **UDP 1813** (accounting). Older systems use 1645 and 1646.
- Encrypts **only the password** in the packet, so protect it with EAP-TLS or PEAP, or a tunnel.

| | RADIUS | TACACS+ |
|---|---|---|
| Transport | UDP | **TCP 49** |
| Encryption | Password only | **Entire payload** |
| AAA | Authentication and authorization combined | **Separated** |
| Typical use | User network access (Wi-Fi, VPN, 802.1X) | Admin access to network devices (router and switch commands) |

🔑 The RADIUS **client** is the switch or AP, not the user's laptop.

> **Exam tip:** "Centralized authentication for Wi-Fi, VPN or 802.1X" = RADIUS. "Admin command authorization on routers, full encryption" = TACACS+. Kerberos is ticket-based SSO in a domain.

## 7. (blank in your list)
Tell me what topic #7 was and I'll add it.
