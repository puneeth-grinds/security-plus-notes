# DOMAIN 5 — Risk Management

> **Risk Management** = structured process organizations use to **identify, analyze, treat, and report risk** to prevent threats to their objectives.

---

## 1. Risk Identification

Proactive process of **identifying and documenting risks** that could prevent an organization from achieving its objectives.

### Asset Identification

Cataloging everything the organization owns or relies on that has value.

| Asset Type | Examples |
|-----------|----------|
| **Hardware** | Servers, laptops, routers |
| **Software** | Operating systems, business applications |
| **Data** | Customer records, financial data |
| **People** | Employees, contractors |
| **Intangible** | Customer trust, brand reputation |

### Stakeholder Ownership

- Every asset and every risk tied to it must have a **clear owner** who is **accountable** for it
- Typically a **manager or business leader**

> 🔑 **No owner = no accountability.** The exam may ask "who is responsible for a risk?" → the **stakeholder/owner** assigned to that asset.

---

## 2. Business Impact Analysis (BIA)

Process of identifying **critical business processes** and evaluating the impact if they are disrupted.

1. **Identify critical processes** → rank them by priority
2. **Categorize impact** → Financial, Operational, Reputational

### Key Recovery Metrics

| Metric | Full Name | What it measures |
|--------|-----------|-----------------|
| **RTO** | Recovery Time Objective | Max time a process can be **down** before impact is unacceptable |
| **RPO** | Recovery Point Objective | Max amount of **data loss** (measured in time) the business can tolerate |
| **MTTR** | Mean Time to Repair | Average time to **fix** a failed system or component |
| **MTBF** | Mean Time Between Failures | Average time a system **runs between failures** — higher = more reliable |

> 🔑 **RTO = how long can we be down? RPO = how much data can we lose?** These two drive backup and disaster recovery planning.

> 🔑 **MTTR = time to fix. MTBF = time between breaks.** High MTBF + low MTTR = a reliable, quickly recoverable system.

---

## 3. Risk Assessment

Taking identified risks and **ranking/prioritizing them** based on severity.

### Risk Scoring

Each risk is rated on two factors: **likelihood** (how probable) × **impact** (how damaging).

| Scoring Type | Method |
|-------------|--------|
| **Qualitative** | Heat maps, graphs — subjective ratings (High/Medium/Low) |
| **Quantitative** | Numbers — dollar values, probabilities, formulas |
| **Hybrid** | Combines both qualitative and quantitative |

### Risk Categories

| Category | What it covers |
|----------|---------------|
| **Operational** | Day-to-day business process disruptions |
| **Financial** | Monetary loss (e.g., ransomware payments, fraud) |
| **Strategic** | Threats to the org's long-term vision and goals |
| **Compliance / Regulatory** | Violations of laws and regulations (HIPAA, GDPR, etc.) |
| **Reputational** | Damage to public trust and brand image |
| **Technical / Cybersecurity** | Malware, unpatched vulnerabilities, system exploits |

> 🔑 **Risk = Likelihood × Impact.** A high-likelihood, high-impact risk goes to the top of the heat map. That's what gets addressed first.

> 🔑 **Qualitative = subjective (heat maps). Quantitative = numbers (dollars).** The exam may ask which method uses a heat map → **qualitative**.

 ## 4. Risk Analysis
 - Analysing each identified risk deeper to understand better and more is called Risk analysis 
 1. Impact
  - magnituder of harm if risk occurs

  2. Likelihood
   - Change of risk occuring in a timeframe 

3. Owner
- Owner of rtisk is respovible for managing it 

4. Current mitigations
- 
controls already in place tro avoiud/motogate the risk 

1. Qualitative risk analysis 
- uses descriptive or catergorical scaled to evaluate the likelihood ad imapct
- dis: results are subjective and need benchmarks before marking in scales 

2. Quantiitauive Risk analysis 
- Assigns hard nuimberical valyues to risk usually in dollars or pribablitlies 
- More objective and specific 