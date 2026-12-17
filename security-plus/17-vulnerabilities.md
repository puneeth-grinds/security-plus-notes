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

## 3. Application Vulnerabilities
- Weakness that exisits in the way that the application handles data, concurrent operations, extneral inputs etc.

1. Race condition 
- A vulnerbailituy that can change the systems behavior depending on the timiung and order of events occuring which are uncontrollapble 

- Time to check  - the moment when application verifies the status of the resource
- Time of use -  the moment when the application uses the resource 
- Use mutexes, semaphores etc to lock the resources from hte moemnt they are checked to use 

2. Maicious update attack
- When a threat actor compromises a legitimate software updae channel to install malicious actovotu/code 
