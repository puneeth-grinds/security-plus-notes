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

## 5. Microservices
- Become the dominant way modern and large scale applications are built 
- Monolithic - the userinterface, business logic and data access layer are all built as a single layer 
- Microservicez - Opposite for monoltihic and each service is built as a seperate layer 

1. Independent scalabiliuty
 - Ability to scale one and required service at a time while keeping the iother services intact 

2.Technology Flexability
- Each team can pick the right tech absed on their usecase 

3. Resilience
- Failure of one servive doesnt impact trhe otgher, eachs ervice is resilient to each othrte 

4. Faster Deployment 
- Small teams can release their servuce manu times a day without coodrinatuing with everyone else 

Risk
1. Larger attack surafce while monoltcs can expose one or 2 ports
2. authenticaton and authorozation - Each serbice needs to authorixer and if compromised atatcker can mnove easily 
3. Increased complexity in motioring and logging
4. Container and orchestration risk 