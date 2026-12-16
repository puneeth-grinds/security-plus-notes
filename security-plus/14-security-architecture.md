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

> On prem: Means the customer owns and operates the hardware in their own building 

## 2. Cloud deployment models 
- there are 3 clouud deployment models 

1. Public cloud 
- The infrastructure is owned and operated by a third party provider and it is shared among different customers
- Risk: Side channel attacks and noisy neighbours

2. Private cloud
- The infrastructure is dedicated to a single org 
- Risk: Cost

3. Hybrid cloud
- It is a combination of public and private cloud 

4. Community Cloud
- Shared between several orgnaizations that have similar requirements
