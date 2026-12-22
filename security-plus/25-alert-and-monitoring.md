# Domain 4 - Alerting and Monitoring

**Alerting and monitoring** is the process of **continuously observing the environment** and **collecting data from the organization's systems** to spot anything suspicious.

## 1. Monitoring Computing Resources

There are **3 main categories** to monitor.

| Category | What it covers |
|---|---|
| **Systems** | The **health and performance of systems**: **CPU utilization, memory usage, disk utilization and processes** |
| **Applications** | The **performance, availability and security** of the software running in the environment |
| **Infrastructure** | The **network, devices, servers and services** that hold the environment together, including **routers, switches, firewalls and load balancers** |

### What to track for applications

| Metric | What it measures |
|---|---|
| **Response time** | How long an application takes to **respond to a request** |
| **Errors** | **Failures** |
| **Transactions** | The **units of work** the application is performing |

**Baseline:** the **normal performance and behavior** of systems, applications and infrastructure **under regular business conditions**. Anything that **deviates from the baseline** is what you investigate.

🔑 Systems = **the machine's health**. Applications = **the software's behavior**. Infrastructure = **the network and devices underneath**. You can only spot abnormal if you know the **baseline**.

> **Exam tip:** "CPU and memory spike on a server" points to system monitoring. "Slow page loads and rising error rates" points to application monitoring. "Router or load balancer status" points to infrastructure monitoring. "Define what normal looks like so deviations stand out" points to a baseline.

## 2. Log Aggregation and Archiving

**Log aggregation** is **consolidating logs from many sources into one central place** so they can be **investigated and observed together**.

| Log source | What it records |
|---|---|
| **Antivirus and endpoint protection** | **Detected and blocked malware**, quarantined files |
| **DLP** | Data **at rest or in motion** behaving unexpectedly, such as **someone trying to send data out** |
| **Vulnerability scanner** | **Which systems have which vulnerabilities**, their **severity**, and which have the **highest priority based on CVSS score** |
| **Orchestration** | From **automation and orchestration** tools: **which automated tasks have run** |
| **OS** | **User logins, privilege escalations, service starts and stops**, to track how a system works at the OS level |
| **Firewall** | **Allowed and denied** traffic at the **port level** |
| **IDS / IPS** | **Suspicious network activity**. An **IDS only logs**; an **IPS logs and can block** |
| **Web proxy** | **Websites visited**, **files downloaded** and **what the user is doing** |
| **Identity provider** | **Authentication and authorization** events |
| **Cloud platform** | **Every API call**, **resource change** and what is happening in the cloud environment |
| **Line of business applications** | Logs from systems such as **CRM** and **ERP** |

**Archiving** is the **long-term storage of logs** for **investigations, regulatory requirements and forensics**.

🔑 Aggregation = **one place to search**. Archiving = **keep it long term**. Firewall logs show **ports**; web proxy logs show **what the user did**; identity provider logs show **who logged in**.

> **Exam tip:** "Correlate events from many devices in one place" points to log aggregation. "Retain logs for years for compliance and forensics" points to archiving. "See which websites a user visited and what they downloaded" points to web proxy logs. "Every API call in the cloud" points to cloud platform logs.

## 3. Alerting and Alert Tuning
- Altering is the process of getting a notification when an monitoring condition is met 