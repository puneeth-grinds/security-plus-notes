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
| **SSH** (Secure Shell) | **TCP 22** | Linux, macOS through terminal| Encrypted command-line access; also used for **SFTP** file transfer |

> 🔑 **Port numbers are exam favorites: RDP 3389, VNC 5900, SSH 22.**

> 🔑 **RDP exposed to the internet is a classic attack target.** Put it behind a VPN or gateway and use strong authentication.

## 5. End-to-End Encrypted Messaging 
- Messages are encrypted on the senders device and only decrypted at the receipents device and this means een the company operating the messaging cannot read the messages 

1. Signal
- developed by the nonprofit signal foundation 
- And uses signal protocol
- Provides forward secrecy and post compromised security

2. WhatsApp
- Owned by meta
- Adopted the same signal protocol and E2E encryption is maintained 
- But whatsApp collects metadata unlike signal 

3. iMessage
- apples proprietary 
- Available between apple fevices
- Fetches receipients public key from applies identity service and then encrypt with tht key before sendiung the message 