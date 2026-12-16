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

## 3. VPN and tunneling 
- A tech that creates a secured network so 2 device can communicate as if they are sitting on the same network 
- tunneling is the underlying mechanism which does this and encrypts the packets 

1. IPSec
- Internet Protocol security and it operates at the network security layer
- We also have AH - Authentication header - does not perivde confidential;ity while we have ESP - Encapsulating security Payload which provides all 3 
- It is of 2 types and is used for site to site VPNs
1. Transport mode tunnel - encrypts the Payload 
2. Runnel mode - Encrpts the entire packet and puts into anothg er new IP packet 

2. TLS/SSL
- Used for HTTPS 
- Operates at Transport layer
- and can use for building VPN 
- Best for remote workforce 

3. SSH
- Secure shell and operates at application layer 
- Provides confiedentialotu and iuntegrity and can also be used as a tunnel through ssh tunnel forwarding 
- Admin access for indiviual services 

- ?full tunnel - Sends every packet through the VPN tunnel 
- Split tunnel - Sends only the corporate traffic to VPN anrd rest all to direct network 