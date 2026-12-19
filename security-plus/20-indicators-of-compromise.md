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

A **running program on a host** that is performing harmful activity.

| Indicator | What it looks like |
|---|---|
| **Unexpected process** | A program that has **no business being on the system** |
| **Unusual parent process** | Every process has a **parent** that launched it. **Microsoft Word spawning PowerShell** is a bad sign |
| **Abnormal resource usage** | A legitimate process has a **typical resource profile**. A **print spooler using 90% CPU** is not right |

🔑 Malicious processes are spotted by **context**: what launched it, what it normally does, and whether it belongs there at all.

> **Exam tip:** "Office application launching a command shell or PowerShell" points to an unusual parent process, typically a **malicious macro**. "Known service with abnormal CPU or memory use" points to an abnormal resource indicator.

## 4. File System Artifacts

When an attacker operates on a system, they leave **footprints** that can be tracked.

| Indicator | What it looks like |
|---|---|
| **Unexpected files** | A file that has **no reason to be where it is** |
| **Modified system files** | A changed system file **no longer matches its original hash**, which shows something is off |
| **Suspicious paths** | Attackers favor **overlooked locations** that defenders rarely check (e.g. temp folders, user profile directories) |
| **Timestamp anomalies** | Attackers **manipulate timestamps** (timestomping) to trick the forensic team, e.g. making a new malicious file look old |

**Detection:** use **EDR** (Endpoint Detection and Response) and **logs**.

🔑 Modified system files tie back to **hash IoCs**: compare the file's current hash to the known-good hash.

> **Exam tip:** "System file's hash no longer matches the baseline" points to a modified system file. "File creation dates that do not fit the incident timeline" points to timestamp manipulation.

## 5. Log Manipulation

When an attacker tries to **cover their tracks**, it is called **log tampering**. Log tampering itself **leaves traces**.

| Indicator | What it looks like |
|---|---|
| **Gaps in log files** | A stretch of time with **no entries**, when events **should have been recorded** |
| **Modified timestamps** | The attacker **alters the timestamp** on a log entry |
| **Deleted events** | Log entries, or the logs **completely**, are deleted |

🔑 The **absence** of logs is itself an IoC. A silent gap during busy hours is suspicious.

> **Exam tip:** "No log entries for a period when the system was active" points to a log gap. "Log entries out of sequence or with inconsistent times" points to modified timestamps.

## 6. Plain-Text Strings

A **plain-text string** is human-readable text found inside binaries, memory or network data, which can reveal what malware is doing.

- The **`strings`** tool exists on **Linux and Windows**. It scans a **file or memory dump** and extracts readable strings **above a set length**.

| Where to look | What it reveals |
|---|---|
| **Strings in binaries** | Running `strings` against a file helps show **what the file is doing** (e.g. URLs, commands, file names) |
| **Strings in memory dumps** | On disk, malware is often **encrypted or packed**. To execute, it must **decrypt in memory**, so a memory dump exposes the readable strings |
| **Strings in network captures** | Capture traffic with **Wireshark or tcpdump**, then search the **packet payloads** for plaintext strings |

🔑 Memory is where hidden malware is **forced to reveal itself**, because it has to be decrypted to run.

> **Exam tip:** "Analyst extracts readable text from a suspicious file or memory dump" points to the `strings` tool. "Packed malware that only shows readable content once running" points to a memory dump analysis.

## 7. Excessive Resource Consumption

A system, process or piece of software **uses more resources than it needs to**.

| Resource | What it can mean |
|---|---|
| **CPU** | **Sustained spikes**, often caused by **cryptojacking** (hidden crypto-mining) |
| **Memory** | Malware **lives in memory** and can consume large amounts of it, and may also **leak data** from it |
| **Network** | **Data exfiltration is loud**: large volumes of data are sent out |
| **Disk** | A **sudden jump in disk usage** can mean the attacker is **archiving data** to prepare it for exfiltration |

🔑 Every one of these is judged against a **baseline**: you can only call it excessive if you know what normal looks like.

> **Exam tip:** "Servers running hot with no matching workload" points to cryptojacking. "Large outbound transfer at 3 a.m." points to data exfiltration. "Large new archive file on a file server" points to data staging before exfiltration.

## 8. Account-Based IoCs

A signal in **authentication logs** that an account is being **targeted** or has been **compromised and taken over**.

| Indicator | What it looks like |
|---|---|
| **Account lockout** | The account is automatically locked after a few **failed** login attempts, which can point to brute force or password spraying |
| **Impossible travel** | A user logs in from **Singapore at 9:15** and from **Brazil at 9:30**. No one can travel that far in 15 minutes, so one of the logins is not the real user |
| **Concurrent sessions** | The **same account** has multiple sessions open in **different geographic locations** at once |

**False positives:** account-based IoCs can fire on innocent activity (e.g. a user on a VPN appearing to log in from another country), so the alert rules need proper **tuning**.

🔑 Account IoCs are caught by **comparing logins against what is physically possible**, not by looking at a single login on its own.

> **Exam tip:** "Same user logs in from two distant countries within minutes" points to impossible travel. "Many accounts locked out in a short window" points to password spraying or brute force.