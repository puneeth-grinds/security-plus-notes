# DOMAIN 3 — Security Infrastructure

> The combination of **hardware, software, networks, and policies** that work together to protect the org from security threats.

---

## 1. Infrastructure Considerations

Architectural choices that determine **how an environment is built, how traffic flows through it, and how easily an attacker can move around**.

| Consideration | What it is |
|---------------|-----------|
| **Device Placement** | **Where** security devices are placed, both **physically and logically**, in the infrastructure |
| **Secure Zones** | A **logical group of systems** that share the **same trust level and security policy** |
| **Attack Surface** | The **sum of every point** an attacker can interact with and potentially exploit |
| **Diversity** | Using **different vendors and technologies** so one outage or flaw isn't catastrophic |

> 🔑 **Smaller attack surface = fewer ways in.** Reduce it by closing unused ports, removing unneeded services, and segmenting.

> 🔑 **Secure zones = same trust level, same policy.** Traffic between zones of different trust is where security devices are placed to inspect it.

---

## 2. Zero Trust Architecture

**Never trust, always verify.** Every request must be **authenticated, authorized, and evaluated**.

| Pillar | What it means |
|--------|--------------|
| **User Authentication** | Strong authentication like **MFA**, plus **continuous authentication** |
| **Device Management** | Checks the **device** against its **inventory** and other endpoint data |
| **Application Access Control** | Trust the **user and device first**; only if both pass, decide **what they're allowed to reach** |

### ZTNA (Zero Trust Network Access)

Creates **direct, brokered tunnels** for a **verified user and verified device** to access a **single sanctioned application**.

> 🔑 **Zero trust = no implicit trust**, even for users already inside the network. Location doesn't grant trust.

> 🔑 **ZTNA = access to one app, not the whole network.** Unlike a traditional VPN, which typically puts the user on the network.

---

## 3. VPN and Tunneling

**VPN** creates a secured network so two devices can communicate **as if on the same network**. **Tunneling** is the underlying mechanism that does this and **encrypts the packets**.

| Protocol | Layer | Used for |
|----------|-------|----------|
| **IPsec** | **Network** layer | **Site-to-site VPNs** |
| **TLS/SSL** | **Transport** layer | **HTTPS**, and building VPNs, best for the **remote workforce** |
| **SSH** | **Application** layer | **Admin access** to individual services; provides **confidentiality and integrity**; supports **tunnel (port) forwarding** |

### IPsec Components

| Component | What it provides |
|-----------|-----------------|
| **AH** (Authentication Header) | Authentication and integrity, **no confidentiality** |
| **ESP** (Encapsulating Security Payload) | **All three**: confidentiality, integrity, and authentication |

### IPsec Modes

| Mode | What it encrypts |
|------|-----------------|
| **Transport Mode** | The **payload** only |
| **Tunnel Mode** | The **entire packet**, then places it inside a **new IP packet** |

### Tunnel Types

| Type | How traffic flows |
|------|------------------|
| **Full Tunnel** | **Every packet** goes through the VPN tunnel |
| **Split Tunnel** | Only **corporate traffic** goes through the VPN; the rest goes **directly to the internet** |

> 🔑 **AH = no encryption. ESP = encryption plus integrity and authentication.** If the question needs confidentiality, the answer is ESP.

> 🔑 **Transport mode = payload only. Tunnel mode = whole packet re-wrapped.** Tunnel mode is the one used between sites.

> 🔑 **Split tunnel is faster but less secure.** Non-corporate traffic bypasses VPN inspection. Full tunnel sends everything through corporate controls.

---

## 4. Remote Access

A method that lets a person or system **interact with another system from somewhere other than its physical console**.

| Protocol | Port | Platforms | Key Points |
|----------|------|-----------|-----------|
| **RDP** (Remote Desktop Protocol) | **TCP 3389** | Windows | **Microsoft proprietary**; full Windows desktop experience; **never expose directly to the internet** |
| **VNC** (Virtual Network Computing) | **TCP 5900** | Linux, Windows, macOS | Uses the **Remote Frame Buffer (RFB)** protocol |
| **SSH** (Secure Shell) | **TCP 22** | Linux, macOS (through the terminal) | Encrypted command-line access; also used for **SFTP** file transfer |

> 🔑 **Port numbers are exam favorites: RDP 3389, VNC 5900, SSH 22.**

> 🔑 **RDP exposed to the internet is a classic attack target.** Put it behind a VPN or gateway and use strong authentication.

---

## 5. End-to-End Encrypted Messaging

Messages are **encrypted on the sender's device** and **only decrypted on the recipient's device**, so even the company operating the messaging service **cannot read them**.

| App | Key Points |
|-----|-----------|
| **Signal** | Developed by the nonprofit **Signal Foundation**; uses the **Signal Protocol**; provides **forward secrecy** and **post-compromise security** |
| **WhatsApp** | Owned by **Meta**; adopted the **same Signal Protocol**, so E2E encryption is maintained; but **collects metadata**, unlike Signal |
| **iMessage** | **Apple proprietary**; available **between Apple devices**; fetches the recipient's **public key from Apple's identity service**, then encrypts with it before sending |

> 🔑 **E2E = only the two endpoints can read the message.** The provider's servers only ever see ciphertext.

> 🔑 **Content encrypted does not mean metadata hidden.** WhatsApp encrypts message content but still collects metadata (who, when, how often). Signal collects far less.

> 🔑 **Forward secrecy = past messages stay safe** even if a key is later compromised.

---

## 6. Security Service Edge (SSE)

A **Gartner-defined** term. A **cloud-delivered security platform** that combines several core controls into a **single service**, moving security and applications **closer to the user**.

| Component | What it does |
|-----------|-------------|
| **SWG** (Secure Web Gateway) | **Cloud-delivered web filtering proxy**; every request passes through it for **filtering, malware inspection, TLS inspection**, etc. |
| **CASB** (Cloud Access Security Broker) | Sits **between users and sanctioned cloud applications**, giving **visibility and control** over how the apps are used |
| **ZTNA** (Zero Trust Network Access) | After authentication, connects the **user and trusted device** only to the **specific application** they're allowed to use, **not the broader proxy/network** |

### CASB Modes

| Mode | How it works |
|------|-------------|
| **Inline** | CASB sits **in the data path** and inspects data **in real time** |
| **API** | CASB **connects to the cloud provider's API** and scans for issues there |

> 🔑 **SWG = web filtering. CASB = cloud app visibility and control. ZTNA = app-specific access.** SSE bundles all three in the cloud.

> 🔑 **Inline = real time (can block). API = scans the cloud service after the fact.** Inline can stop a bad upload as it happens; API mode finds issues already in the service.

## 7. File Transfer Security 
- FTP is no longer trusted because it transfers everything, username, pwd and the file contents in clear text over TCP port 21

1. SFTP - SSH File transfer Protocol
- Seperate protocol that runs as a subsystem as SSH 
- Uses TCP 22
- Linux and Unix and used for uploading a file via script 

2. FTPS  - FTP secure
- Regular FTP with a TLS wrapper added above
- Implicit FTPS - uses port 990 and TLS handshakes starts immediately
- Explicit FTPS - TCP port 21 and client issues AUTH TLS to change the FTP to FTPS

3. SCP - Secure Copy Protocol
- Another protocol that runs over SSH on TCP
- Instead it is used for simple file copy and copy file from A to B and cant transmit

4. MFT - Managed file Transfer
- A category of enterprose products that wraps file transfer with audits, governance and automation 
