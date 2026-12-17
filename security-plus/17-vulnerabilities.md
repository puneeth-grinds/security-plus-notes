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

## 3. Code Vulnerabilities
- Flaws that live in the source code itself, written by developers during software deployment process

1. Hardcoded secret
- Any sensitive credential or piece of authentication data that has been written directrly into the source code of an application 

2. Unsafe exception handling 
- Exception handling is the code hat catches those errors and decides on how to respond
- ?Unsafe exception handling is the situation where the application either fails to handle those exception conditions or behave i such a way it can pose a security threat 

1. Verbose error messages - Gives back the user on details that are meant to be internal like config details etc.
2. Exceptions swallowed silently - Applications catch exceptios and run normally without logging those excepton 
3. Failopen behavior - Occurs when a security cehck exceptopn causes the sysetm to perform allow action rather than deny 
