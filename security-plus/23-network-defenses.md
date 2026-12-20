# Domain 4 - Network Defenses

The set of controls that **monitor the network and keep attackers out of the organization**.

## 1. Network Segmentation

Dividing a single flat network into **smaller, isolated zones** and then **enforcing strict rules about which zones may talk to each other**.

| Method | How it works |
|---|---|
| **VLAN** (Virtual LAN) | A **logical broadcast domain on a Layer 2 switch**. A single switch can be divided into **multiple separate zones** |
| **Subnets** | **Layer 3** segmentation: breaking an IP range into **smaller subnets** |
| **Screened subnet / DMZ** | An **isolated network segment between the trusted internal network and the untrusted internet** |
| **Security groups** | The **cloud-native way** to segment at a fine level (microsegmentation). A kind of **virtual firewall** |

🔑 VLAN = **Layer 2**. Subnet = **Layer 3**. The DMZ is where **internet-facing servers** sit so a breach does not land on the internal network.

> **Exam tip:** "Place public web servers where a compromise cannot reach the internal network" points to a screened subnet (DMZ). "Control traffic between cloud workloads" points to security groups.

## 2. Firewalls

The foundational technology that **controls which network traffic is allowed to pass**.

| Type | How it works |
|---|---|
| **Stateless firewall** | Examines **each packet in isolation**, checks it against the ruleset and **allows or drops** it. It **does not remember previous packets** |
| **Stateful firewall** | Keeps a **state table of every active connection** passing through it |

**Rule order:** rules are evaluated **from top to bottom**.

### Layer 4 vs Layer 7 firewalls

| Type | What it inspects |
|---|---|
| **Layer 4 firewall** | The **traditional firewall**. Decides using **transport layer information only** |
| **Layer 7 firewall** (**NGFW**, next-generation firewall) | **Inspects the application payload** and checks for **malicious activity** as well |

🔑 Stateless asks "**does this packet match a rule?**" Stateful asks "**does this packet belong to a connection I already know?**" Layer 4 looks at the **envelope**; Layer 7 looks **inside**.

> **Exam tip:** "Firewall that remembers active connections" points to stateful. "Inspects application content to block malicious payloads" points to a Layer 7 firewall, or NGFW.

**UTM** (Unified Threat Management) is a **single device that bundles multiple security functions into one box**.

## 3. Web Application Firewall (WAF)

A **Layer 7 security device** that sits **in front of the web application** and **inspects every HTTP and HTTPS request** coming in. A traditional firewall only sees that traffic is going to **port 443**, while a WAF **understands what the traffic actually contains**.

| Capability | How it works |
|---|---|
| **Signature-based protection** | Detects **common known web attacks**, such as **SQL injection**, and **blocks them before they reach the application** |
| **Anomaly and behavior-based protection** | **ML-based**: the WAF **learns the application's normal behavior** and flags anything abnormal |
| **Rate limiting** | Lets only a **set number of requests** through in a given time frame |
| **Bot management and DDoS protection** | Protects against **DDoS and bot attacks** |
| **Virtual patching** | You write a rule that **blocks a certain type of request until the real patch is applied** |

🔑 A **traditional firewall** asks "**which port?**" A **WAF** asks "**what is this web request trying to do?**" **Virtual patching** buys time while the application is fixed.

> **Exam tip:** "A known SQL injection flaw cannot be patched for two weeks" points to virtual patching on a WAF. "Traffic to port 443 is allowed, but the web requests are malicious" is the case a WAF catches and a traditional firewall misses.

## 4. Intrusion detection and prevention 
- IDS - Intrusion detection system is a monitoring tool that analyzes traffic or systemn activity, compares it with what it sees with a detection logic and alerts when something is suspicious 
- It does not block the attackm but akters
- IPS - Intrusion Pevention system, can detect the suspicious anamoly and block or drop it 
 
1. Network based Intrusion detection system  and Network based Intrusion Pevention system
- Also called as NIDS,  NIPS
- Sits between the networks and monitors all ther traffic going through the netwoek and alerts or drops the traffic 

2. Host based Intrusion detection system  and Host based Intrusion Pevention system
- Also called as HIPS, HIDS
- Run as an agent on a workstation and monitor the activitiy of the host and perform actions 

1. signature based detection 
- Based on common known patterns 

2. Anaoloy based detection 
- systen builds a baseline of norimal behavior and alerts 

3. Behavior based 
- Combines both signature and anamokly and then matyches to framework based on. the activit happening 
