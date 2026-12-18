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

---

## 4. Spoofing

When an attacker **forges a piece of information** so traffic or messages **look like they came from someone else**.

| Type | What it is |
|------|-----------|
| **IP Spoofing** | Attacker **forges the IP address in the header of an IP packet** |
| **MAC Spoofing** | Attacker **changes their hardware (MAC) address** to **impersonate another device** |
| **ARP Spoofing / ARP Poisoning** | Attacker sends **fake ARP messages** that **link their MAC address to a legitimate IP**, so **packets come to their device** instead of the intended target |
| **Email Spoofing** | Attacker **forges the "From" address** so the recipient sees a message that **looks like it came from someone they trust** |

### Three Defenses Against Email Spoofing

| Control | What it does |
|---------|-------------|
| **SPF** (Sender Policy Framework) | A **DNS record** listing the **IP addresses authorized to send email** for a domain |
| **DKIM** (DomainKeys Identified Mail) | A **cryptographic signature** on each email |
| **DMARC** | **Ties SPF and DKIM together**, and tells receivers **what to do when a message fails** |

> 🔑 **ARP poisoning is the classic way around a switch.** It redirects traffic to the attacker, setting up an on-path (man-in-the-middle) attack or sniffing.

> 🔑 **SPF = who may send. DKIM = was it signed and unaltered. DMARC = policy on failures (none, quarantine, reject).**

> 🔑 **IP spoofing is how DNS amplification works** (ties back to DDoS): the attacker forges the victim's IP as the source.

---

## 5. On-Path Attacks

An attacker **positions themselves between two communicating parties** to **intercept and steal information**. Also called a **man-in-the-middle (MITM)** attack.

| Attack | What it is |
|--------|-----------|
| **ARP Poisoning** | Attacker sends **fake ARP messages** that **link their MAC address to a legitimate IP**, so traffic flows through them and they can steal information |
| **SSL Stripping** | The user types **example.com without specifying HTTPS**. The attacker sits in the middle and **keeps the user on plain HTTP** instead of letting them be redirected to HTTPS, so the page loads **with no encryption** and the attacker can **read the packets** |
| **Session Hijacking** | Attacker **steals a valid session token** and **impersonates the victim** |

> 🔑 **SSL stripping exploits the first unencrypted request.** The victim never reaches the secure version of the site. **HSTS** (HTTP Strict Transport Security) defends against it by forcing browsers to use HTTPS.

> 🔑 **Session hijacking skips the password entirely.** The token proves the user already logged in, so MFA doesn't help once the token is stolen. Defend with HTTPS, secure cookie flags, and short session lifetimes.

> 🔑 **On-path = ARP poisoning is the setup, SSL stripping and session hijacking are what the attacker does from there.**

---

## 6. DNS Attacks

**DNS (Domain Name System)** translates **human-friendly names into IP addresses**.

| Attack | What it is |
|--------|-----------|
| **DNS Cache Poisoning** | Attacker **corrupts a DNS resolver's cache with false records**, so users are sent to the wrong address |
| **DNS Hijacking** | Attacker **takes control of the DNS path itself** (for example, the DNS settings or server) |
| **DNS Amplification** | A **reflected DDoS technique** that uses **DNS servers to flood the victim** with large responses |
| **DNS Tunneling** | **Hides non-DNS data**, like **stolen files**, **inside DNS queries or responses** |

> 🔑 **Cache poisoning = bad data in the resolver's cache. Hijacking = control of the DNS path.** Poisoning affects everyone who uses that resolver until the bad record expires.

> 🔑 **DNS tunneling is a data exfiltration technique.** DNS traffic is often allowed through firewalls, so attackers hide data in it. Detect with unusual query volume, very long or random-looking domain names.

> 🔑 **DNSSEC** protects against cache poisoning by digitally signing DNS records so resolvers can verify they are genuine.

---

## 7. Protocol Downgrade Attacks

An attacker **forces two communicating parties to fall back to a weaker, older, or more vulnerable version of a protocol** than they would normally use.

| Attack | What it is |
|--------|-----------|
| **SSL Stripping** | Attacker sits in the path and **prevents HTTP from being upgraded to HTTPS** |
| **POODLE** | **Forces the client and server to fall back to an old SSL version** (SSL 3.0) instead of the newer protocols |
| **FREAK and Logjam** | Exploit the **export-grade cryptography** baked into **earlier SSL and TLS versions** |

> 🔑 **Downgrade = make them use the weak version.** The attacker doesn't break strong crypto; they trick both sides into not using it.

> 🔑 **Defense: disable old protocols.** Turn off SSL 2.0/3.0 and TLS 1.0/1.1 on servers so there is nothing to fall back to (ties to the broken protocols in Cryptographic Vulnerabilities). Use HSTS to stop SSL stripping.

> 🔑 **Export-grade crypto = deliberately weakened encryption** from older US export rules. FREAK and Logjam trick servers into using it, then break it.

---

## 8. Rogue Devices

An **unauthorized device on the network** that an **attacker or a careless insider plants**.

| Type | What it is |
|------|-----------|
| **Rogue Access Point** | A wireless access point **connected to the corporate network without authorization** |
| **Evil Twin Wi-Fi Network** | A **special kind of rogue device** designed to **impersonate a legitimate one** |
| **Rogue DHCP Server** | Hands out **IP addresses and other network settings** to clients. DHCP has **no authentication by default**, so an attacker acting as a DHCP server can **offer malicious information** |

> 🔑 **Rogue AP = unauthorized AP on your network. Evil twin = fake copy of a legitimate network.** Both are rogue devices; the evil twin is the impersonating kind.

> 🔑 **A rogue DHCP server can redirect all traffic.** It can hand out a malicious default gateway or DNS server, which sets up on-path attacks and DNS redirection. Defend with **DHCP snooping** on switches.

> 🔑 **Careless insiders count too.** An employee plugging in a personal router or AP creates a rogue device with no malicious intent.