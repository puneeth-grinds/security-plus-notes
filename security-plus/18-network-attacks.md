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

## 3. Sniffing 
- the process of intercepting network traffic and reading or analysixng the contents of those packets 

- On a wired network any packet going through the hub is broadcasted to every port and any device on that port can see the data 
- On a switch it goes onlt to t he intended device tho 
- On a wireless network, sniffing can be easy
- For network sniffing we can use tools like wireshark and tcpdump 
- tcpdump is a command line packet capture utility that ships with almsot every linux and unix system 
