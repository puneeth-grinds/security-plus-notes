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

---

## 7. File Transfer Security

**FTP is no longer trusted.** It sends everything, including **username, password, and file contents, in clear text** over **TCP port 21**.

| Protocol | Port | Key Points |
|----------|------|-----------|
| **SFTP** (SSH File Transfer Protocol) | **TCP 22** | A **separate protocol** that runs as a **subsystem of SSH**; common on Linux/Unix; used for **uploading files via script** |
| **FTPS** (FTP Secure) | **990** (implicit) / **21** (explicit) | **Regular FTP with a TLS wrapper** added on top |
| **SCP** (Secure Copy Protocol) | **TCP 22** (over SSH) | Runs over SSH; used for **simple file copy from A to B** |
| **MFT** (Managed File Transfer) | N/A | A **category of enterprise products** that wraps file transfer with **auditing, governance, and automation** |

### FTPS Modes

| Mode | How it works |
|------|-------------|
| **Implicit FTPS** | Uses **port 990**; the **TLS handshake starts immediately** |
| **Explicit FTPS** | Uses **TCP port 21**; the client issues **AUTH TLS** to upgrade FTP to FTPS |

> 🔑 **SFTP ≠ FTPS.** SFTP = SSH-based (port 22). FTPS = FTP plus TLS (ports 990 or 21). The exam loves this confusion.

> 🔑 **Explicit FTPS keeps port 21 and upgrades with AUTH TLS. Implicit FTPS uses port 990 and starts encrypted.**

> 🔑 **MFT is a product category, not a protocol.** It adds audit trails, governance, and automation around file transfers.

---

## 8. Out-of-Band Management

Administering network and infrastructure devices over a **dedicated network separate from the production network**.

| Approach | What it is |
|----------|-----------|
| **Out-of-Band (OOB)** | Management happens on a **dedicated, separate network** |
| **In-Band** | Management happens over the **same production network** — **risky** |

### Why OOB?

| Benefit | Why |
|---------|-----|
| **Reliable access during outages** | Admins can still reach devices when the production network is **down** |
| **Isolated network** | Management traffic is **kept away** from production traffic and users |
| **Regulatory compliance** | Meets requirements to **separate management from production** |

### OOB Methods

| Method | How it works |
|--------|-------------|
| **Dedicated Console Access** | A **console server** is connected to the console ports of every infrastructure device (routers, switches, etc.) |
| **Dedicated Management Interfaces** | Most enterprise switches and routers have a **dedicated management port** that is **never connected to production** |
| **Logical Out-of-Band** | **Fully separate VLANs and hardware**, kept apart from the production infrastructure |

> 🔑 **OOB = separate management network.** If production goes down, you can still reach and fix the devices.

> 🔑 **In-band management is risky.** If the production network is down or compromised, you lose access to the very devices you need to fix, and management traffic is exposed to production threats.

---

## 9. Identity Management

The set of processes that define **who and what can do what** at the infrastructure level.

| Concept | What it is |
|---------|-----------|
| **gMSA** (Group Managed Service Account) | A **special Active Directory account** introduced by **Microsoft**, designed to **run services on behalf of a human** |
| **Least Privilege Access** | Every account, **human or service**, gets **only the permissions its responsibility requires, and nothing more** |
| **Privilege Creep** | The **slow, quiet accumulation of permissions** on a single account over time |

> 🔑 **Least privilege applies to service accounts too**, not just people.

> 🔑 **Privilege creep happens when access is added but never removed**, for example after job changes. Regular access reviews are the fix.

> 🔑 **gMSA = service account managed by AD.** AD handles its password automatically, so no human knows or manually rotates it.

---

## 10. Failure Modes

A **predefined behavior** of a system when it **stops working correctly**.

| Mode | What happens on failure | Trade-off |
|------|------------------------|-----------|
| **Fail Closed** | **Blocks** traffic and operations; the system is **locked down** | **Secure**, but hurts **availability** |
| **Fail Open** | **Allows** traffic and access to pass | **Preserves availability**, but **very risky** |

> 🔑 **Fail closed = security first. Fail open = availability first.** The exam asks which to choose based on what the system protects.

> 🔑 **Example:** a firewall that fails closed blocks all traffic (secure, but outage). A firewall that fails open lets everything through (no outage, but unprotected).

> 🔑  Perimeter firewall usually fails close while Inline IPS deployments fail open 