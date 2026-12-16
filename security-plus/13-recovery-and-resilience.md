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

---

## 6. Backup Strategies

Practices and policies that determine **how data is copied, where it's stored, and how copies are used** when needed.

### Key Concepts

| Concept | What it means |
|---------|--------------|
| **Retention** | How long backup data is kept before being **overwritten or deleted** — often driven by regulatory requirements |
| **Immutability** | Backup data **cannot be modified or deleted** by anyone until the retention period expires |
| **Restoration Testing** | Regularly **test backups by restoring data** and verifying it works — done on a schedule |

### Retention Scheme: Grandfather-Father-Son (GFS)

- **Son** = daily backups, kept for a **short time**
- **Father** = weekly backups, kept **longer**
- **Grandfather** = monthly/yearly backups, kept **even longer**

### Backup Scope

| Type | What it copies |
|------|---------------|
| **Full Backup** | Complete copy of **all data** every time it runs |
| **Incremental Backup** | Only data changed since the **most recent backup** (any type) |
| **Differential Backup** | All data changed since the **last full backup** |

> 🔑 **Incremental = since last backup (any). Differential = since last FULL backup.** Incremental is faster to create but slower to restore. Differential is the opposite.

> 🔑 **Immutable backups are the ransomware defense.** If attackers can't modify or delete backups, the org can always restore clean data.

### 3-2-1-1-0 Backup Rule

| Number | Meaning |
|--------|---------|
| **3** | Keep **3 copies** of data |
| **2** | Store on **2 different media types** |
| **1** | Keep **1 copy offsite** |
| **1** | Keep **1 immutable copy** |
| **0** | **0 restoration errors** (verified by testing) |

> 🔑 **3-2-1-1-0 is the gold standard backup rule.** The "0 errors" part ties back to restoration testing — backups are useless if they can't be restored.

---

## 7. Resilience Testing

Techniques to verify the **disaster recovery / resilience plan actually works** before you need it for real.

| Method | What it does |
|--------|-------------|
| **Failover Testing** | Deliberately shift operations from primary to backup system to **verify failover works** — scheduled during low-traffic windows with rollback plans |
| **Simulation** | Create a realistic disaster scenario **without disrupting** real operations |
| **Parallel Processing** | Run primary and secondary systems **at the same time** to verify the backup can handle the load |

### Simulation Types

| Type | How it works |
|------|-------------|
| **Tabletop Simulation** | Stakeholders gather (in person or virtual) and **talk through** how they would respond — discussion only, no real systems touched |
| **Technical Simulation** | Run a **simulated attack** to test how the technical side unfolds from the participants |

> 🔑 **Tabletop = discussion only. Technical simulation = hands-on test.** Tabletop is cheapest and easiest; technical simulation is more realistic.

> 🔑 **Failover testing needs a rollback plan.** If the failover itself fails, you need a way back to the primary system.

---

## 8. Disaster Recovery and Business Continuity

| Concept | What it is | Owned by |
|---------|-----------|----------|
| **Disaster Recovery (DR)** | Recover the org's **IT-critical functions** after a disruption | **Cybersecurity team** |
| **Business Continuity (BC)** | Ability of the org to **continue operating** during a disruption | **Senior leadership** |

> 🔑 **DR = get IT back up. BC = keep the business running.** DR is tactical (systems), BC is strategic (operations).

> 🔑 **Ownership matters for the exam.** DR = cybersecurity team. BC = senior leadership / executive management.

---

## 9. Capacity Planning

Process of determining the **resources an org needs** to meet expected demand — cost-effectively and on time. Prevents both **under-provisioning** (not enough) and **over-provisioning** (wasted spend).

| Capacity Type | What it covers |
|--------------|----------------|
| **Compute** | Processing power available to **run workloads** |
| **Storage** | How much data can be held — **primary, secondary, and backup** storage |
| **Network** | **Bandwidth, throughput, and requests** the network can handle |
| **Personnel** | How many people, what **skills**, and how much they're needed |

> 🔑 **Capacity planning isn't just hardware.** Personnel capacity (people and skills) is just as important — and easy to forget on the exam.

> 🔑 **Under-provisioning = outages. Over-provisioning = wasted money.** Capacity planning finds the balance.

---

## 10. Recovery Metrics

| Metric | Full Name | What it measures |
|--------|-----------|-----------------|
| **RTO** | Recovery Time Objective | Max time a process can be **down** before impact is unacceptable |
| **RPO** | Recovery Point Objective | Max amount of **data loss** (measured in time) the business can tolerate |
| **MTTR** | Mean Time to Repair | Average time to **fix** a failed system or component |
| **MTBF** | Mean Time Between Failures | Average time a system **runs between failures** — higher = more reliable |

### Key Formulas

- **Availability = MTBF / (MTBF + MTTR)**
- Shorter RTO = more expensive recovery architecture

> 🔑 **RTO = time down. RPO = data lost.** RTO asks "how long can we be offline?" RPO asks "how much data can we afford to lose?"

> 🔑 **MTBF = reliability. MTTR = repairability.** High MTBF + low MTTR = high availability. The formula is an exam favorite.