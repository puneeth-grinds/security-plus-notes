# Domain 2 - Indicators of Compromise

An **Indicator of Compromise (IoC)** is a piece of forensic evidence showing that a system, network or account has been breached or compromised.

## 1. Hash IoCs

A **hash** is a cryptographic fingerprint of a file. Changing a **single bit** in the file changes the hash significantly.

| Algorithm | Output | Notes |
|---|---|---|
| **MD5** (Message Digest 5) | **128-bit** digest, shown as **32 hexadecimal characters** | Cryptographically **broken**, but still used to **identify malware** |
| **SHA-256** | **256-bit** digest, shown as **64 hexadecimal characters** | Used by modern applications |

### How hashes are used

- **Malware identification:** when a new ransomware variant is found, researchers obtain the sample, calculate its **MD5 and SHA-256**, and **publish them as IoCs**. Defenders **search for those hashes** in their environment to confirm whether they were attacked or breached.
- **Integrity checking:** a matching hash proves the file has **not been altered**.

🔑 A hash IoC matches only the **exact file**. Change one bit and the hash changes, which is why **polymorphic malware** evades hash-based detection.

> **Exam tip:** "Published file fingerprints used to search for known malware" points to hash IoCs. "Verify a file was not modified" points to hashing for integrity.

## 2. Network IoCs

Digital addresses that **connect your systems to the attacker's infrastructure**.

| Indicator | What it is |
|---|---|
| **Malicious / known-bad IP addresses** | A numeric address used to locate a device on a network. When a researcher sees malware **calling out to a certain IP**, that IP is **published as malicious** to spread awareness. Some IPs are simply **known to perform malicious activity** |
| **Domain names** | Human-readable names that **resolve to an IP**. Malware may use a **DGA** (Domain Generation Algorithm) to generate **hundreds of domain names**, so it can still reach the attacker even when some domains are **taken down** |
| **C2 servers** (Command and Control) | A single server or group of servers the attacker uses to **send commands to malware** running on victim machines |
| **Phishing domains** | Attacker registers **look-alike domains** that mimic real organizations |

🔑 Network IoCs are **blockable**: once an IP or domain is published as malicious, defenders can **block and alert** on traffic to it. A **DGA** defeats a static domain blocklist, because the domains keep changing.

> **Exam tip:** "Malware beaconing out to a server for instructions" points to a C2 server. "Hundreds of random-looking domains" points to a DGA. "Domain that closely resembles a real brand" points to a phishing domain.

## 3. Malicious Processes
- A running program on a host that is performing harm ful activity on a host 

1. Unexpected process
- A program that simply that has no usiness being on the systemn 

2. Unusual Parent processes
- Every process has a parent, a process that launched it.
- Example: Microsoft word spawning a Powershell is not a good sign

3. Proceesses that are consuming abnormal resources
- A legitimiate process typically has a resource usage profile, a print spooler consuming 90% CPU is not right 
