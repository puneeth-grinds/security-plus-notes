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

## 2. Configuration vulnerabitlitews
- Weakness created by the way we deploy and setup our configurations in our system

1. Open ports and services
- Every running services listens on a port and an open port to the network can invite the attackers to exploit theservice

2. Misconfigurtation
- A setting that is not optimcally tuned for security 

3. Public Repositories
-  repo can be set to public and anybody can see it, havin thr source code open and can also leak sensitive credentials in git and hence leading to an attacker to exploit it 

4. Public Objecty stotrage 
- Storage servuces like S3 making it ppublicly accessible can be catastrophic 

5. 