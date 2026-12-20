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
- Foundational technology which controls which network traffic is allowed to go 

1. Stateless firewall
- Examines each packet in isolation, checks the ruleset and drops or allows
- It does not remember the previous packets 

2. Stateful firewall
- Keeps a state table fo every active connection passing through 

- Rules are evaluated from top to bottom 

- Layer 4 and Layer 7 firewall
- Layer 4 firewall is called as a traditional firewall it makes decision based only on the transport layer iunformation 
- Layer 7 firewall is a NGFW; it inspects the applkicaion firewall payuload and checks for malicious activitues as well 

