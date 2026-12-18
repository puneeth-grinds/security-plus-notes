# DOMAIN 2 — Network Attacks

---

## 1. DDoS (Distributed Denial of Service)

**Overwhelming servers or applications with fake requests** so they **can't handle real requests** from legitimate users.

| Attack | What it is |
|--------|-----------|
| **Flood Attack** | A specialized DoS attack where **large numbers of packets are sent to a single server or host** |
| **Ping Flood** | A type of flood attack where the attacker **sends a flood of ping (ICMP echo) requests** |
| **SYN Flood** | Sends **many SYN requests** but **never completes the TCP three-way handshake**, leaving the server holding half-open connections |
| **Permanent DoS (PDoS)** | Exploits a **security flaw to reflash the firmware**, **breaking the device** so it needs replacement or repair |
| **Fork Bomb** | **Creates a large number of processes** that **eat up system resources** |

> 🔑 **SYN flood = never finishes the handshake.** The three-way handshake is SYN, SYN-ACK, ACK. The attacker skips the final ACK, so the server's connection table fills up.

> 🔑 **Permanent DoS destroys the device itself**, not just the service. Other DoS attacks end when the flood stops; PDoS leaves the hardware broken.

> 🔑 **A fork bomb is NOT a worm.** It exhausts resources on the **local system** by spawning processes; it doesn't spread to other machines on its own.

### DDoS vs DoS

| Term | What it is |
|------|-----------|
| **DoS** | Attack carried out from a **single device** |
| **DDoS** | An **advanced DoS attack** that uses **multiple bots or devices** instead of a single device |
| **DNS Amplification Attack** | Generates a **high volume of DNS traffic** using a **spoofed IP address** (the victim's), so the **responses flood the victim** |

> 🔑 **DDoS = many sources (a botnet). DoS = one source.** Many sources makes it hard to block by filtering a single IP.

> 🔑 **DNS amplification = small spoofed requests, large responses sent to the victim.** The attacker spoofs the victim's IP, so DNS servers send their (much larger) replies to the victim.

---

## 2. Botnets

A **network of compromised devices** (called **bots** or **zombies**) that are **remotely controlled by an attacker** **without the owners' knowledge**. Botnets are what power DDoS attacks.

### C2 (Command and Control) Models

| Model | How it works |
|-------|-------------|
| **Centralized C2** | Every bot connects to **one or a small number of servers** held by the attacker |
| **Peer-to-Peer C2** | Bots **talk to each other** instead of a single server |
| **Domain Generation Algorithm (DGA)** | Bots **generate hundreds of domains**; the attacker needs to **register only one** of them to issue commands |

### What Botnets Are Used For

| Use | What it is |
|-----|-----------|
| **DDoS** | Using many bots to flood a target |
| **Credential Stuffing** | Taking **compromised passwords from old breaches** and **trying them on other sites** |
| **Cryptojacking** | **Mining cryptocurrency** on the victim's machine **without the owner's knowledge** |

> 🔑 **Centralized C2 is easiest to take down** (block or seize the server). P2P and DGA exist to make takedown harder.

> 🔑 **DGA makes blocking domains hard.** Defenders would have to block hundreds of generated domains, while the attacker registers just one.

> 🔑 **Credential stuffing works because of password reuse** (ties to Domain 4 password best practices).

---

## 3. Sniffing

**Intercepting network traffic and reading or analyzing the contents of the packets.**

| Network type | How easy is sniffing? |
|--------------|----------------------|
| **Wired with a hub** | Every packet is **broadcast to every port**, so **any connected device can see the data** |
| **Wired with a switch** | Traffic goes **only to the intended device** |
| **Wireless** | Sniffing is **easy**, since the signal travels through the air |

### Sniffing Tools

| Tool | What it is |
|------|-----------|
| **Wireshark** | **GUI** packet capture and analysis tool |
| **tcpdump** | **Command-line packet capture utility** that ships with almost every **Linux and Unix** system |

> 🔑 **Hub = broadcasts to everyone (easy to sniff). Switch = sends only to the destination.** A switch limits passive sniffing, but attackers can get around it with attacks like ARP poisoning or MAC flooding.

> 🔑 **Encryption defeats sniffing.** A sniffer can still capture encrypted packets, but can't read the contents (use HTTPS, TLS, VPNs, WPA3).

## 4. Spoofing 
- When an attacker forges some piece of infromation so the traffic and emssages looks like they came from someebody else 

1. IP spoofing 
 - When attacker forges the IP address in the header of an IP packet 

2. MAC Spoofing 
- When an attacker changes the hardware address, also called as MAC address on. their networtk address to impersonate another device 

3. ARP Spoofing/ ARP poisoning 
- When an attacker sends a fake Adress Resolution protocol (ARP) to link they MAC to a legitimiate IP so the packets comne to their device instead of the intended target 

4. Email Spoofing 
- when an attacker forges the from address in an email so that the recipient sees a message that looks like it came from someone they trust 

- there are 3 types to fight email spoofing 
1. SPF - Sender policy framework
- A DNS Record listing IP addresses that are authorized to send email over a certain domain

2. DKIM - Cryptographic signature for a email you used

3. DMARC - Ties SPF and DKIM together 
