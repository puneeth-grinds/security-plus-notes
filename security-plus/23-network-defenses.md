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

## 4. Intrusion Detection and Prevention

| System | What it does |
|---|---|
| **IDS** (Intrusion Detection System) | A **monitoring tool** that analyzes traffic or system activity, **compares it against detection logic**, and **alerts** when something is suspicious. It **does not block** the attack |
| **IPS** (Intrusion Prevention System) | Detects the suspicious activity and **blocks or drops it** |

### Where it runs

| Placement | How it works |
|---|---|
| **NIDS / NIPS** (network-based) | Sits **between networks**, **monitors all traffic** passing through, and **alerts or drops** it |
| **HIDS / HIPS** (host-based) | Runs as an **agent on a workstation**, **monitors the host's activity** and **takes action** |

### Detection methods

| Method | How it works |
|---|---|
| **Signature-based** | Matches **common known patterns** |
| **Anomaly-based** | Builds a **baseline of normal behavior** and **alerts on deviations** |
| **Behavior-based** | **Combines signature and anomaly detection**, then **matches the activity to a framework** based on what is happening |

🔑 IDS **detects and alerts**. IPS **detects and blocks**. Signature-based catches **known** attacks; anomaly-based can catch **new** ones but produces more **false positives**.

> **Exam tip:** "Alerts the SOC but does not stop the traffic" points to an IDS. "Automatically drops the malicious traffic" points to an IPS. "Agent installed on a server" points to a host-based system. "Baseline of normal behavior" points to anomaly-based detection.

## 5. Wireless Intrusion Prevention (WIPS)

Wireless networks are **tricky to defend because the coverage area is very large**. A **WIPS** is a system that **monitors the radio frequency spectrum around the facility** and **protects against wireless attacks**.

**Response:** it can **alert**, or **send deauthentication frames** to **block the attack**.

| It detects | What it means |
|---|---|
| **Rogue access points** | **Any unauthorized wireless access point connected to the organization's network** |
| **Evil twin** | An access point that **impersonates a legitimate one** |
| **Unauthorized clients and ad hoc networks** | Detects when a **corporate laptop acts as an ad hoc connection point** or **starts sharing its connection** |
| **Brute force and known wireless exploit signatures** | **Signatures of known brute force attacks** and other known wireless exploits |

🔑 A WIPS **watches the airwaves**, not just the wired network, and it can **actively disconnect** the attacker with deauthentication frames.

> **Exam tip:** "Detect an unauthorized access point plugged into the network" points to rogue AP detection. "Fake access point copying the company's network name" points to an evil twin. "Monitors the radio spectrum around the building" points to WIPS.

## 6. Network Access Control (NAC)

NAC **decides whether a device is allowed to join the corporate network at all**.

| Method | How it works |
|---|---|
| **Captive portal** | A **web page that makes the user accept the acceptable use policy**. It **does not offer much security** |
| **802.1X** | The **IEEE standard for port-based NAC**, used widely in enterprises |
| **Endpoint posture and compliance checking** | **Checks the actual security state of the device** (for example patches and antivirus) **before granting access** |

🔑 A captive portal is about **agreement**, not **security**. 802.1X controls **who** gets a port, and posture checking controls **whether the device is healthy enough**.

> **Exam tip:** "Hotel or guest Wi-Fi page that asks users to accept terms" points to a captive portal. "Authenticate a device before the switch port is enabled" points to 802.1X. "Quarantine a laptop with outdated patches" points to posture checking.

## 7. Content Filtering and DLP
- Inspect data across nertwork and decides what can enter and what can leave the network 
- DLP is principle of stopping sensitive data leave network 

1. data at rest
- Data not used and is stored

2. Data in motion 
- Data flowing withiun th network 

3. data in use 
- data bei nf processes/ data being actively manopulated on a endpoint 

1. Agent based archtiecture
- Agents are installed on the deviuce and it does the monitorin g 

2. Centralized proxy solutions 
- It is network based to perfrom the aboe operations

- Multiple orgs does a combinatio nof both called as SSE 


## 8. Email security 
1. SPF - List of IP addresses that can send emails from a vertain domain 

2. DKIM - Cryptographic signature on. the email to verify

3. DMARC - Comibnations of both 

4. BIMI - Lets a domain owner publish, in their DNS, a pointer to a logo image and an optional verified mark certificate