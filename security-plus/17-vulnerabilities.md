# DOMAIN 2 — Vulnerabilities

> A **weakness that threats can exploit** to cause harm or damage.

---

## 1. Legacy and Rogue Systems

Devices that have **fallen out of IT lifecycle management**.

| Type | What it is |
|------|-----------|
| **Unsupported Products** | Vendor has **stopped supporting** the product: **no technical support and no patches** |
| **Unpatched Systems** | Device or app is **still supported** by the vendor, but **available patches haven't been applied** to existing vulnerabilities |
| **Obsolete Systems** | Technology **functionally replaced by newer alternatives**, even if it still technically works |
| **Unmanaged Systems** | A device **connected to the network** but **not enrolled in any enterprise management tools** |
| **Rogue Device** | Hardware **connected to the enterprise network without authorization** |
| **Shadow IT** | Any service employees **use without alerting the enterprise or the security team** |

> 🔑 **Unsupported = vendor won't patch. Unpatched = vendor patched, you didn't apply it.** The exam tests this difference.

> 🔑 **Unmanaged ≠ rogue.** Unmanaged devices may be legitimate but invisible to management tools; rogue devices were never authorized at all.

> 🔑 **Shadow IT is about services (cloud apps, tools), not hardware.** Rogue device is the hardware equivalent.

---

## 2. Configuration Vulnerabilities

Weaknesses created by **how systems are deployed and set up**.

| Type | What it is |
|------|-----------|
| **Open Ports and Services** | Every running service **listens on a port**; a port **open to the network** invites attackers to **exploit the service** |
| **Misconfiguration** | A setting that is **not tuned for security** |
| **Public Repositories** | A repo set to **public** lets anyone see the **source code**, and may **leak sensitive credentials** committed to Git, which an attacker can exploit |
| **Public Object Storage** | Storage services like **Amazon S3** made **publicly accessible** can be **catastrophic** |

> 🔑 **Close what you don't use.** Open ports and unneeded services widen the attack surface, so disable or block them.

> 🔑 **Public by mistake is the classic cloud breach.** Public S3 buckets and public repos with leaked secrets are among the most common real-world causes.

> 🔑 **Never commit credentials to Git**, even in private repos. Once pushed, they remain in the history and are exposed if the repo ever goes public.

---

## 3. Application Vulnerabilities

Weaknesses in **how an application handles data, concurrent operations, and external inputs**.

| Type | What it is |
|------|-----------|
| **Race Condition** | A vulnerability where the system's behavior **changes depending on the timing and order of events** that **can't be controlled** |
| **Malicious Update Attack** | A threat actor **compromises a legitimate software update channel** to install **malicious code** |

### Race Condition: TOCTOU

| Term | What it is |
|------|-----------|
| **Time of Check (TOC)** | The moment the application **verifies the status of a resource** |
| **Time of Use (TOU)** | The moment the application **actually uses the resource** |

An attacker slips in **between check and use** to change the resource.

**Fix:** use **mutexes, semaphores, or other locks** to hold the resource **from the moment it is checked until it is used**.

> 🔑 **Race condition = the gap between check and use.** Locking closes the gap.

> 🔑 **Malicious update = trusted channel, bad payload.** Victims install the malware willingly because it looks like a legitimate update; a type of supply chain attack. Mitigate by verifying **digital signatures and hashes** on updates.

---

## 4. Code Vulnerabilities

**Flaws that live in the source code itself**, written by developers during the software development process.

| Type | What it is |
|------|-----------|
| **Hardcoded Secret** | Any **sensitive credential or authentication data written directly into the application's source code** |
| **Unsafe Exception Handling** | **Exception handling** is code that **catches errors and decides how to respond**. It is **unsafe** when the application **fails to handle exceptions** or **behaves in a way that creates a security threat** |

### Unsafe Exception Handling Patterns

| Pattern | What happens |
|---------|-------------|
| **Verbose Error Messages** | Gives users **details meant to stay internal** (e.g., configuration details) |
| **Exceptions Swallowed Silently** | App **catches exceptions and runs normally without logging** them |
| **Fail-Open Behavior** | A **security check exception causes the system to allow** the action **instead of denying** it |

> 🔑 **Hardcoded secrets live forever in the source and its history.** Anyone with code access (or a public repo) gets the credentials. Store secrets in a secrets manager instead.

> 🔑 **Verbose errors help attackers map the system.** Show users a generic message; log the details internally.

> 🔑 **Silent swallowing hides attacks.** No log = no detection. **Fail-open** ties back to Domain 3 failure modes: a failing security check should **deny**, not allow.

---

## 5. OS and Virtualization Vulnerabilities

### OS-Based Vulnerabilities

The **operating system** is the master control that runs a system's operations.

| Type | What it is |
|------|-----------|
| **Kernel Flaw** | A **bug or weakness in the core of the OS** that can **break the system** |
| **Privilege Escalation Path** | A **sequence of steps** an attacker uses to move an account from **lower to higher privilege** |

### Virtualization Vulnerabilities

A **single server runs multiple VMs**, which a **hypervisor** manages.

| Type | What it is |
|------|-----------|
| **VM Escape** | An attacker **breaks out of a guest VM** and gains access to the **underlying hypervisor** or **other VMs on the same host** |
| **Shared Resource Attacks** | Exploiting the fact that **multiple VMs on the same physical host share resources** like **GPU and memory** |

> 🔑 **Kernel = the core of the OS.** A flaw there affects everything built on top of it, so attackers target it for full control.

> 🔑 **VM escape is the worst virtualization flaw.** The hypervisor controls every VM on the host, so breaking out of one guest can expose them all.

> 🔑 **Shared resource attacks connect to the "noisy neighbor" and side-channel risks** of public cloud (Domain 3 deployment models).

---

## 6. Cryptographic Vulnerabilities

Weaknesses in the **cryptographic algorithms, key sizes, implementations, or protocols** we rely on for security.

| Type | What it is |
|------|-----------|
| **Weak Algorithms** | An algorithm that has been **mathematically broken** |
| **Short Key Sizes** | A **strong algorithm with a key that is too short** can be defeated by **brute force** |
| **Improper Implementation** | A **strong algorithm and a proper key size** can still be attacked easily if **implemented badly** |
| **Broken Protocols** | Protocols with **known flaws**, such as **SSL 2.0 and SSL 3.0** |

### Recommended Key Sizes

| Type | Recommended |
|------|------------|
| **Symmetric** | **256-bit** |
| **Asymmetric (RSA)** | **2048-bit minimum**, with **3072 or 4096** for stronger protection |

> 🔑 **Three things must all be right: strong algorithm, adequate key size, correct implementation.** One weak link breaks the whole chain.

> 🔑 **Don't invent your own crypto.** Use well-tested, standard libraries, since improper implementation is a common cause of real-world breaks.

> 🔑 **SSL 2.0 and 3.0 are broken. TLS 1.0 and 1.1 are deprecated. Use TLS 1.2 or 1.3.**

---

## 7. Zero-Day Vulnerabilities

A flaw in **hardware or software that is unknown** (to the vendor) and has **no patch available**.

| Term | What it refers to |
|------|------------------|
| **Zero-Day Vulnerability** | The **flaw itself** |
| **Zero-Day Exploit** | The **code or working technique** that takes advantage of the flaw |
| **Zero-Day Attack** | The **actual attack carried out** using the zero-day vulnerability |

### Why Zero-Days Are Dangerous

| Reason | What it means |
|--------|--------------|
| **No patch available** | There is **nothing to install** to fix it |
| **No signature available** | Signature-based tools (antivirus, IDS/IPS) **can't recognize it** |
| **No one knows** | **Vendor and customers are unaware** of the flaw |

> 🔑 **Vulnerability = flaw. Exploit = the tool. Attack = the act.** The exam tests whether you can tell the three apart.

> 🔑 **Signature-based detection fails against zero-days.** Behavior-based and anomaly-based detection, plus defense in depth (segmentation, least privilege), reduce the damage.

---

## 8. Credential and Identity Provider Vulnerabilities

### Credential Vulnerabilities

| Type | What it is |
|------|-----------|
| **Unmanaged Credential** | A credential **not tracked, rotated, or monitored** as part of formal **identity governance** |
| **Stale Credential** | A credential **left un-updated** and **attached to an entity that no longer exists** |

### Identity Provider (IdP) Vulnerabilities

| Term | What it is |
|------|-----------|
| **Identity Provider (IdP)** | The system that **authenticates users** and **issues tokens or assertions** that other applications trust |
| **IdP Vulnerabilities** | Weaknesses in the IdP that, if exploited, can **compromise thousands of applications** at once |

> 🔑 **Stale and unmanaged credentials are quiet backdoors.** Nobody is watching them, so misuse goes unnoticed. Fix with inventory, rotation, and removal at deprovisioning (ties to orphaned accounts in Domain 4).

> 🔑 **The IdP is a single point of failure.** Every app trusts its tokens, so compromising it lets an attacker access all of them. Protect it with MFA, tight admin access, and monitoring.

---

## 9. Wireless Vulnerabilities

| Technology | Vulnerabilities and key points |
|------------|-------------------------------|
| **Wi-Fi** | Risks come from **evil twin attacks** and **weak encryption** (see below) |
| **Bluetooth** | **Eavesdropping**, **bluejacking**, and similar attacks |
| **Zigbee** | **Low-power wireless protocol** used in **home appliances** |
| **Z-Wave** | **Low-power home automation** protocol, **similar to Zigbee** |
| **NFC** (Near Field Communication) | **Very short-range** wireless used in **cards and tap-to-pay**; attackers use **two devices to extend the radius** (relay attack) |
| **RFID** (Radio Frequency Identification) | **Wider range**; used in **inventory tracking, access control badges, and passport chips** |

### Wi-Fi Threats

| Threat | What it is |
|--------|-----------|
| **Rogue Access Point** | An **unauthorized access point** connected to your network, often by someone with **malicious intent** |
| **Evil Twin** | A **malicious AP that mimics a legitimate** corporate or public Wi-Fi network |

> 🔑 **Rogue AP = unauthorized AP on your network. Evil twin = fake copy of a legitimate network.** One is plugged into your network, the other imitates it.

> 🔑 **NFC is short range, but a relay attack extends it.** Two attacker devices pass the signal between a victim's card and a distant reader.

> 🔑 **RFID has a longer range than NFC**, so badges and tags can be read from further away. Shielded sleeves and encryption reduce the risk.

---

## 10. Mobile Vulnerabilities

| Vulnerability | What it is |
|---------------|-----------|
| **BYOD Risks** | **Bring Your Own Device** lets users use **personal smartphones and tablets** to access **corporate resources**. Risk: users may **not patch** their devices, so an **MDM solution** is needed |
| **Mobile Malware** | **Trojans and malware** that target users' **personal and financial information** |
| **Jailbreaking and Rooting** | **Bypassing the manufacturer's built-in security restrictions** to gain **admin access** to the OS |
| **Sideloading Apps** | Installing apps **from outside the official app store** |

> 🔑 **Jailbreaking = iOS. Rooting = Android.** Both remove the OS's built-in protections.

> 🔑 **BYOD needs MDM.** Mobile Device Management enforces patching, encryption, and remote wipe on devices the company doesn't own.

> 🔑 **Sideloaded apps skip the store's vetting**, which is the main reason they are riskier.

---

## 11. LLM Vulnerabilities

| Vulnerability | What it is |
|---------------|-----------|
| **Training Data Exposure** | LLMs are trained on **large data sets** that may contain **sensitive organizational information**, and attackers can try to **extract it** |
| **Prompt Injection** | An adversary **inserts malicious instructions into the prompt** to **override the system's intended behavior** |
| **Hallucination** | The LLM states information that **sounds right but is fabricated or false** |
| **Data Leakage** | **Sensitive information ending up where it shouldn't be** |

### Slopsquatting

Attackers **register domains and publish malicious packages** using the **exact names that LLMs hallucinate**. A developer who trusts the LLM's suggestion **installs the malicious package**.

> 🔑 **Prompt injection = hijacking the model with instructions.** It's the LLM equivalent of injection attacks: untrusted input is treated as commands.

> 🔑 **Slopsquatting = hallucination turned into a supply chain attack.** Always verify that a package exists and is legitimate before installing it, even if an LLM suggested it.

> 🔑 **Hallucination is a reliability risk, not an attack.** It becomes a security issue when people act on fabricated output without checking it.