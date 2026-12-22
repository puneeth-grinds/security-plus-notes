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

## 2. Log aggregattion and archiving 
- Log aggregation is thwe processes of conolidating logsd from various sources to a centralized place to later investogate and observe them is called log aggregation 

1. Antivirus and endpoint protection logs 
- Report detected and blocked malware, quarantiuned logs etc.

2. Data Loss prevention logs
- Logs that monitor data in rest, or motion and alert when these data are behaving the way noit expected like someone trying to send data oiujt etc.

3. Vulnerability scanner logs
- Produce reports and logs on which sysem has which vulkns, theyre severity and which has the highest prioroity based on he CVSS score 

4. Orchestration logs
- Come from automation and orchestratin logs, can say what automated tasks have been do ne 

5. OS logs
- User logins, privilige escalations, service starts and stops etc. All of these will be recorded to track the working of a system at the OS levvel

6.  Firewall logs=
- Records allowed and denies logs at the port level 

7. IDS and IPS logs
- Logs that are coming when something suspicious are happening at the network level, where IDS records the log and does nothing while IPS can record the log and can block the happening activity 

8. Web proxy logs
- Logs that are gicing data on websites visited, downlaoded file and what the user is doing 

9. Identity provider logs 
- Authentication and authorization logs

10.Cloud Platform logs
- Capture every API call, resource change and what is happening in Cloyd enmvironement 

11. Line of Business application logs 
- Logs related to customer relatonship management system, enterprise resource planning etc.

Archiving is the long term storage of lgs for investiogfating, regulatory and also for forensics
