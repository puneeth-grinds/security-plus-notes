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

2. Network IoCs
- Digital addresses that connect your systems to attackers infrastructure  

1. Malicious IP addresses
- Numeric address used to locate a device on a network 
- When an researcher notices that a malware piece of code is calling out to a certain IP, that IP can be published as malicious IP to spread awareness

2. Domain name
- Human readbale name that resolves to an IP
- Domain generation algorithm, generates 100s of domain names that the malware can use to reach the attacker even tho certtain are taken down for 

1. Command and control servers. C2C
- A C2 server is a group of small servers or a singel server that thr attacker uses to send commands to malware running on victims machine 

2. Phisning domains
- Attacker register look alie domains that mimic real organizations 
3. Known Bad IP addresses
- We have certain IP addresses that are known to perform malicious activities
