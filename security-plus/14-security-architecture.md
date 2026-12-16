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

## 3. Infrastructure as Code - IaC
- practising and managing your infrastructure through codes/ machine readable files

1. Consistency
- Because the same code is used to build every env

2. Version control
- It can be checked into git and can review changes

3. Speed
- Can spin up servers with just in few minutes through a single pipeline

4. Repeatbilitry
- Deploy the same changes in single command in another region 

- With these advantage we have risks as well 
1. Template security
- If attacker can modify the IaC template they can add a backdoor 

2. Secret management 
- Managing secrets to spin up servers needs to be checked carefully 

3. Drift detection 
- Happens when the live env changes but the Iac template doesnt 

- Idempotence - running the same code 10 times should produce the same exact result 
- Moodular Templates - resuse common building blocks 
- Policy as code. - Let users write rules that block dangerous configs being deployed