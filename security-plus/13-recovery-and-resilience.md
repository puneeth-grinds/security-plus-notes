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

## 2. Platform Diversity 
- Practise of usng multiple dofferet tech platforms to avoid having all the services depend on a single ppoint of faiuliure

1. More than one type of vendor, one type of hardware and virtualization 

1. Vendor platform dvesity 
- Uing mre than ne software vemdpr pr loud provider fr critical services

2. Hardware diversity 
- Using equipment from than one hardware manufacturer

3.Virtualized diversity 
- Use more than one. hypervisor or containe platform across the env 
