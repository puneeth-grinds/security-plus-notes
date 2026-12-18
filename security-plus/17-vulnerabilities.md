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

## 5. OS and virutalization vulnerabilities
1. OS based vulnearbilities
- Master control that runs the operatios of a system 

1. Kernel flaw
- Bug or weakness in the core of OS and can break the system 

2. Privilige escalation path 
- Sequence of steps an attacker can get an account from lower privilige to higher privilige attack 

2. Virtualization Vulnerabilkitles
- Single Server to running multople VMs
- Hypervisior manages them 

1. VM escape
- When an attacker breaks out of a guest VM and gains access to underlying hypervisor or to other VMSs reunnin the same host 

2. Shared resource attacks 
- Taking advantages of multiples virtual mach nes on the same physical h. ost sharing their resources like GPU, memory etc 


## 6. Cryptographic vulnerabilties
- These are weakness in cryptographic algorithms, key sizes, implementation or protocols that we rely on to provide security

1. Weak algorithms 
- One that has been mathematically broken 

2. Key sizes
- If the key is too short with a strong algorithm, the attacker can guess with bruteforce attack 
- symmetric recommended are 256, Asymmetric: 2048 with 3072 or 4096 

3. Improper implementation 
- With a strong algorithm and appropriate key eize having an improper implementation of those can lead to easy attacks

4. Broken protocols
- Protcols like TLS2.0 or 3.0 which are broken 
