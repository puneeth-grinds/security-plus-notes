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

- UTM - Unified threat management - A single device that bundles multiple security fuinctions into one box 

## 3. Web application Firewall
- A layer 7 security device and sits infront of your network and can inspect everu http and https traffic comning in
- Traditional firewall cna onlu see traffic going to port 443, but WAF is inteliget and can undestand the traffiuc coming in a more intellifentr way 

1. Signature based protection againstr werb attacks
- It can detect the most common known attacks like SQL injection and bloick it before reaching the application itsrelf 

2. Anamolu and behavipr based protection 
- ML based; firewall examne and learn from. app behavior and flag som ethign abnormal 

3. Rate limiting request
- Lets only a certain amount of request passthrough in a given time frame 

4. Bot management and DDoS
- Provides protection against DDoS and bot attacks 

5. Virutal patching 
- a WAF can let ytou writew a rulw wher it canb b lock a certain ty pe of request iuntil the patching is done 
