# DOMAIN 3 — Recovery and Resilience

> **Resilience** = ability of a system to keep operating or bounce back quickly when something bad happens. **Recovery** = the process of getting services back up and running after a disaster.

---

## 1. Recovery Sites

Alternate sites the org can **fail over to** when a disaster takes out the primary site.

| Site Type | What it is | Recovery Time | Cost |
|-----------|-----------|---------------|------|
| **Hot Site** | Fully equipped, fully operational, **mirrors primary in real time** | Fastest | Highest |
| **Warm Site** | Partially operational, most hardware in place, **data not always current** | Medium | Medium |
| **Cold Site** | Bare minimum — building and power only, **no servers, no data** | Slowest | Cheapest |

### Key Considerations

- Site selection depends on **RTO (Recovery Time Objective)** — how fast you need to be back up
- **Geographic placement matters** — keeping recovery and primary sites in the same location means the same disaster can hit both

> 🔑 **Hot = ready now (expensive). Warm = mostly ready (moderate). Cold = empty building (cheap but slow).** The exam tests cost vs speed trade-offs.

> 🔑 **Never co-locate recovery and primary sites.** A hurricane, flood, or earthquake that hits one will hit the other. Geographic separation is critical.

---

## 2. Platform Diversity

Using **multiple different technology platforms** to avoid all services depending on a single point of failure.

| Type | What it means |
|------|--------------|
| **Vendor / Platform Diversity** | Use more than one **software vendor or cloud provider** for critical services |
| **Hardware Diversity** | Use equipment from more than one **hardware manufacturer** |
| **Virtualization Diversity** | Use more than one **hypervisor or container platform** across the environment |

> 🔑 **Diversity = no single point of failure.** If one vendor, hardware line, or hypervisor has a vulnerability or outage, the others keep running.

> 🔑 **Trade-off: diversity increases resilience but adds complexity.** More platforms = more skills needed to manage them.

---

## 3. Redundancy Strategies

Architectural techniques to **distribute workloads and tolerate failures** so the service remains available.

| Strategy | What it does |
|----------|-------------|
| **Load Balancing** | Distributes workload across multiple resources so **no single resource gets overloaded** |
| **Clustering** | Ties multiple servers together so they act as a **single system** |
| **Auto-Scaling** | Automatic **addition or removal** of servers based on demand |
| **High Availability (HA)** | Designing systems to keep running with **minimal downtime** |
| **Multi-Cloud** | Distributes workloads across **different cloud providers** |

### Clustering Types

| Type | How it works |
|------|-------------|
| **Active-Passive** | One node handles all work, the other **waits on standby** for failover |
| **Active-Active** | Both nodes **share the workload** simultaneously |

> 🔑 **Active-Active = both working. Active-Passive = one working, one waiting.** Active-Active gives better performance; Active-Passive is simpler.

> 🔑 **Auto-scaling ≠ load balancing.** Load balancing distributes traffic across existing servers. Auto-scaling adds or removes servers based on demand. They often work together.

---

## 4. Storage Redundancy (RAID)

**RAID (Redundant Array of Independent Disks)** — combines multiple physical drives into a single logical volume for better **performance and/or fault tolerance**.

| RAID Level | Method | Min Drives | Redundancy | Key Point |
|-----------|--------|-----------|------------|-----------|
| **RAID 0** | Striping (no parity) | 2 | **None** | Performance boost only — one drive fails, all data lost |
| **RAID 1** | Mirroring | 2 | **Excellent** | Every block written to 2 drives simultaneously |
| **RAID 5** | Striping + parity | 3 | Survives **1 drive** failure | Parity = calculated value that reconstructs lost data |
| **RAID 6** | Striping + double parity | 4 | Survives **2 drive** failures | RAID 5 with a second parity block |
| **RAID 10** | Mirroring + striping | 4 (always even) | **High** | Combines RAID 1 + RAID 0 — high cost, high performance + redundancy |

> 🔑 **RAID 0 = fast but NO redundancy. RAID 1 = mirrored. RAID 5 = parity (1 failure). RAID 6 = double parity (2 failures). RAID 10 = mirror + stripe.**

> 🔑 **RAID 0 is the exam trap.** It looks like redundancy because it's RAID, but it provides ZERO fault tolerance — it's performance only.

> 🔑 **RAID is NEVER a substitute for real backups.** RAID protects against drive failure, not ransomware, accidental deletion, or corruption.

---

## 5. Power Redundancy

Power can **surge, sag, drop, or disappear** — all critical threats to infrastructure.

| Device | What it does |
|--------|-------------|
| **UPS (Uninterruptible Power Supply)** | Battery-backed device that provides power when **mains power fails** — typically minutes to hours |
| **RPS (Redundant Power Supply)** | A second power supply installed **inside the same server or network device** |
| **Power Generator** | Converts mechanical energy (diesel/petrol) to **electrical energy** for extended outages |
| **Surge Protector** | Protects devices from **sudden spikes in power or voltage** |

> 🔑 **UPS = short-term bridge. Generator = long-term power.** UPS keeps things alive until the generator kicks in.

> 🔑 **Surge protector ≠ UPS.** A surge protector only blocks spikes — it does NOT provide backup power during an outage.

## 6. Backup stratergies
- Practise and policies thgat determine how users copy our data, where they store and how those copies of data are used when they are needed 
 
1. Retention
- how long the data will be kept before they are overwritten or deleted 
- this can also depend on the regulatory rules 
- Grandgfather-father-son scheme -Keep dailyu backups for a short time, weeklu backups longer and montly/yearly backups for even longer 

2. Immutability
- The data cannot be modified or overwritten by anyone until a certain retentio period is over 

3. Scope
- How much data users copy when we need irt 
- Full backup - complete copy of the entire data when the backups run
- Incremental - Copy only the data that has changed since the moist revent basckup
- dfferential bakcip - Copies all the data that has changed sincer the last 

4. Restoration Testing
- Test the backjup data by restoring the data and checkingf if it works as iut needs t happen and happens oin a shcuedle 
