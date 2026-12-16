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

## 2.Zero Trust Architecture
- Never trust and always verify 
- Every request must  be authenticated, authorized and evaluated 

1. User authentication 
- Use strong authentication like MFA 
- Continous authentication 

2. Device Management
- Zero trust also checks for the device from its inventory and other endpopints

3. Application Access Control
- Trust the user and device first, if passed then decide what they are allowed to reach.

- ZTNA - Zero trust network access
- Create direct, brokered tunnels for a verified user and verified device to access a single sanctioned application 
