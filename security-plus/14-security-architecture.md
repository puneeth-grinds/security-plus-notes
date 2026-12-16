# DOMAIN 3 — Security Architecture

---

## 1. Cloud Computing

Delivery of **computing services over the internet** from a provider.

| Model | Provider manages | Customer manages |
|-------|-----------------|------------------|
| **IaaS** (Infrastructure as a Service) | Physical hardware | **OS, middleware, apps, data** — raw VMs, storage volumes, and network components that the customer configures and maintains |
| **PaaS** (Platform as a Service) | Hardware, **OS, middleware** | **Deploying applications** (and their data) |
| **SaaS** (Software as a Service) | The **entire application** | **Data** and user access |
| **Serverless** | **Everything** — servers are never a concern | Only the **function/application logic** |

> 🔑 **Responsibility shifts to the provider as you go IaaS → PaaS → SaaS.** More control = more customer responsibility. More managed = less control.

> 🔑 **Serverless ≠ no servers.** Servers still exist — the provider just handles them entirely. You only write the function.

> 🔑 **On-premises** = the customer owns and operates the hardware in their **own building**. No cloud provider involved.

---

## 2. Cloud Deployment Models

| Model | What it is | Key Risk |
|-------|-----------|----------|
| **Public Cloud** | Owned and operated by a **third-party provider**, shared among multiple customers | **Side-channel attacks** and **noisy neighbors** |
| **Private Cloud** | Infrastructure **dedicated to a single organization** | **Cost** |
| **Hybrid Cloud** | **Combination** of public and private cloud | Complexity of managing both |
| **Community Cloud** | Shared between **several organizations with similar requirements** | Shared governance |

> 🔑 **Public = shared, cheapest. Private = dedicated, costliest.** The exam ties each model to its main risk: public → side-channel/noisy neighbor, private → cost.

> 🔑 **Community cloud = shared by orgs with common needs** (e.g., several hospitals or government agencies with the same compliance rules).

---

## 3. Infrastructure as Code (IaC)

Managing and provisioning infrastructure through **code / machine-readable files** instead of manual setup.

### Advantages

| Advantage | Why |
|-----------|-----|
| **Consistency** | The same code builds **every environment** |
| **Version Control** | Templates can be **checked into Git** and changes reviewed |
| **Speed** | Spin up servers in **minutes** through a single pipeline |
| **Repeatability** | Deploy the same changes with a **single command** in another region |

### Risks

| Risk | What it means |
|------|--------------|
| **Template Security** | If an attacker can **modify the IaC template**, they can add a backdoor to everything it builds |
| **Secret Management** | Secrets used to spin up servers (keys, passwords) must be **handled carefully**, not hardcoded in templates |
| **Drift Detection** | **Live environment changes but the IaC template doesn't** — the template no longer reflects reality |

### Best Practices

| Concept | What it means |
|---------|--------------|
| **Idempotence** | Running the same code **10 times produces the exact same result** |
| **Modular Templates** | **Reuse common building blocks** instead of rewriting them |
| **Policy as Code** | Write **rules that block dangerous configurations** from being deployed |

> 🔑 **IaC = consistency + speed, but a compromised template compromises everything built from it.** Protect templates like production code.

> 🔑 **Idempotent = safe to re-run.** Same input, same result, no duplicate resources or side effects.

> 🔑 **Policy as Code is the guardrail.** It stops insecure configs (e.g., a public storage bucket) before they ever reach production.

> 🔑 **Drift = live environment ≠ template.** Usually caused by manual changes made directly to servers.

---

## 4. Operational Technology (OT)

Technology that **runs physical processes** rather than business applications (factories, power plants, utilities).

**Priority:** OT = **Safety and Availability**. IT = **Confidentiality, Integrity, Availability (CIA)**.

| Term | What it is |
|------|-----------|
| **ICS** (Industrial Control System) | Computer-based systems that **monitor and control industrial processes** |
| **SCADA** (Supervisory Control and Data Acquisition) | Used to **supervise broader ICS**, often spread across multiple sites |
| **PLC** (Programmable Logic Controller) | **Rugged computers** that run code on the **industrial floor** |
| **DCS** (Distributed Control System) | Controls processes **confined to a single facility** |
| **Air-Gapped Network** | A network **physically isolated** from all other networks |

> 🔑 **OT puts safety and availability first.** A patch that reboots a PLC could stop a production line or endanger people, so downtime is far costlier than in IT.

> 🔑 **SCADA = broad supervision (multi-site). DCS = single facility. PLC = the controller on the floor.**

> 🔑 **Air gap = physical isolation**, the classic protection for OT/ICS. No network path in or out.

---

## 5. Microservices

The dominant way modern, large-scale applications are built.

| Architecture | How it's built |
|--------------|---------------|
| **Monolithic** | UI, business logic, and data access layer built as a **single unit** |
| **Microservices** | The opposite — **each service is built as a separate, independent unit** |

### Advantages

| Advantage | What it means |
|-----------|--------------|
| **Independent Scalability** | Scale **one required service** at a time without touching the others |
| **Technology Flexibility** | Each team picks the **right tech for its use case** |
| **Resilience** | **Failure of one service doesn't impact the others** |
| **Faster Deployment** | Small teams release their service **many times a day** without coordinating with everyone |

### Risks

| Risk | Why |
|------|-----|
| **Larger Attack Surface** | A monolith exposes one or two ports; microservices expose **many more** |
| **Authentication and Authorization** | **Every service** must authenticate/authorize — if one is compromised, the attacker can **move laterally** |
| **Monitoring and Logging Complexity** | Many services = logs and traces spread **across many places** |
| **Container and Orchestration Risk** | Services typically run in containers, so **container and orchestrator (e.g., Kubernetes) security** become critical |

> 🔑 **Monolith = one block. Microservices = many small independent services.** Microservices gain scalability and resilience but pay with a bigger attack surface.

> 🔑 **Compromise one service, move laterally to the rest.** Strong per-service authentication is the key defense.

---

## 6. Network Segmentation

Breaking a network into **isolated pieces** to **block or slow the movement of attackers**.

### Logical Segmentation

Uses **software and configuration** to create separate network zones on the **same physical hardware**.

| Method | What it is |
|--------|-----------|
| **VLANs** | Use **tags inside Ethernet frames** to create separate **broadcast domains** |
| **Subnets** | **Logical division** of an IP network |
| **Security Groups** | A **firewall attached to a workload** |

### Physical Segmentation

Uses **separate hardware**. An **air gap** is an example.

| Type | Strength |
|------|---------|
| **Logical** | Cheaper and flexible, but an attacker can potentially **break the software boundary** |
| **Physical** | **Stronger**, since there's no shared hardware to break through |

### Microsegmentation

Placing a **firewall around every single workload**, the most granular form of segmentation.

> 🔑 **Logical = software/config on shared hardware. Physical = separate hardware.** Physical is stronger but costlier and less flexible.

> 🔑 **Microsegmentation = one firewall per workload.** Even if an attacker lands on one workload, every other workload still has its own barrier.

> 🔑 **Segmentation limits lateral movement.** If one segment is compromised, the attacker can't freely reach the rest.

---

## 7. Technical Considerations

Factors to weigh when designing or choosing an architecture.

| Consideration | What it means |
|---------------|--------------|
| **Availability** | **Percentage of uptime** |
| **Resilience** | Ability of the system to **keep operating under a disruption** |
| **Proprietary vs Open Source** | Proprietary is **vendor-managed**; open source is **publicly available** |
| **Usability** | Controls shouldn't be **so tight that users create workarounds** |
| **Responsibility** | Understanding **who is responsible for what** (e.g., provider vs customer) |
| **Compute** | The **processing capacity** the architecture can deliver |
| **Power Requirements** | The **power or resources** needed to run the infrastructure |
| **Ease of Recovery** | **How quickly** the system can be recovered |

> 🔑 **Availability = uptime %. Resilience = keeps working during a disruption.** Related but not the same: availability is measured, resilience is a capability.

> 🔑 **Too-tight security backfires.** If controls hurt usability, users find workarounds that bypass them.

---

## 8. Business Considerations

| Consideration | What it means |
|---------------|--------------|
| **Data Sovereignty** | Data is subject to the **laws of the country where it is physically stored** |
| **Data Classification** | **Labeling data by sensitivity** |
| **Cost** | The **monetary** side of architecture decisions |
| **Ownership** | **Who legally owns** the data and infrastructure |
| **Environmental Considerations** | The **physical environment** conditions (e.g., heat, power, climate) |
| **Scalability** | Ability to **grow as demand grows** |
| **Risk** | Every architecture carries risk, so **being aware of it and planning to handle it** matters |

### Scalability Types

| Type | How it grows |
|------|-------------|
| **Vertical Scaling** | Make **one system bigger** (more CPU, RAM) |
| **Horizontal Scaling** | Build **multiple systems** and spread the load |

> 🔑 **Data sovereignty = where the data physically sits decides which laws apply.** A key reason orgs pick cloud regions carefully.

> 🔑 **Vertical = bigger box. Horizontal = more boxes.** Horizontal scaling also improves resilience, since losing one node doesn't take everything down.