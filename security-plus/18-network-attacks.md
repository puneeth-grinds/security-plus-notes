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

## 2. Botnets 
- A network of compromised devices called bots or zobines that are remotely controlled bty attacker without the owners knowledge 
- Botnets are used by DDoS

1. Centralizexd c2
- Every bot connects to one or small number of servers that is hold on a attacker

2. Peer to Peer C2
- Bots talk to each other instead of talking t a single servr 

3. domain generation algorithm 
- Bots create 100's of domains and attackers needs to register only one domain to carry out the attack 

Bots are used for :
1. DDos - Distribuyted denial of service
2. Credential stuffinhg - Takes comprmosed passwords from old sites and use them against other sites 
3. Cryptojacking - Mine cryptos on victims machine without the owner knowledge '

