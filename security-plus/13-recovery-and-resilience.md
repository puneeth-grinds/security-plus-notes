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

## 4. Storage redudancy 
- RAID - Redudant Array of Independent Disk
- Combines multiple physical drives into a single logical storage that the OS sees as one volume 
- Btter performance and fault tolerance 

1. RAID 0
 - uses Stripping with no parity; stripping is data splitting into blocks and the blocks are wrotten across all of the drives in an array 
- Provides no redudnacy but big boost in performance

2. RAID 1
- Uses mirroring; Every block of data is written to 2 drove at th same time 
- Excellent fault tolerance uses 2 drives

3. RAID 5
- atripping with Parity;  A calulcated value that recontructys he lost data when a drive fals 
- at least 3 drives

4. RAID 6
- stripping with doube parity; It is RAID 5 with a second parity that can survive failure of 2 drives

5. RAID 10 
- Combines mirroring and stripping 
- at least 4 drives and should always be even 
- high cost