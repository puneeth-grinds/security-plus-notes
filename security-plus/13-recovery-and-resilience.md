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

## 3. Redudancy Stratergies
- Archiectureal techniques to distribute workloads and tolerate failures so the service remains available 

1. Load balancing 
- The process of distributing workload acorss multiple resources so no each resource gets overloaded

2. Clustering 
- Tying mutiple servers to a single server so it acts as a single system 
- ACtive passive cluter - One node handles all the wwork while other waits for failovers 
- Active Active clsuter - Both nodes sahre the workload among them

3. Auto scaling 
The automatic addition or removal of server based on the demand 

4. High availability
- Keeping a system up with less downtime 

5. Multi ckloud systen 
- Distribute work among different cloud providers
