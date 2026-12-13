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

---

## 4. Risk Analysis

Analyzing each identified risk **deeper** to understand its full picture.

### Four things to analyze per risk:

| Factor | What it means |
|--------|--------------|
| **Impact** | Magnitude of harm if the risk occurs |
| **Likelihood** | Chance of the risk occurring within a given timeframe |
| **Owner** | Person responsible for managing the risk |
| **Current Mitigations** | Controls already in place to avoid/reduce the risk |

### Qualitative vs Quantitative Analysis

| Type | Method | Limitation |
|------|--------|-----------|
| **Qualitative** | Descriptive/categorical scales (High/Medium/Low) | Subjective — needs agreed benchmarks before scoring |
| **Quantitative** | Hard numerical values — dollars, probabilities | More objective and specific, but requires reliable data |

> 🔑 **Risk Analysis ≠ Risk Assessment.** Assessment = rank and prioritize. Analysis = dig deeper into each risk (impact, likelihood, owner, existing controls).

---

## 5. Risk Calculations

The **quantitative side** of risk analysis — helps compare the **cost of a risk** vs the **cost of a control**.

| Metric | Full Name | What it is | Formula |
|--------|-----------|-----------|---------|
| **SLE** | Single Loss Expectancy | Dollar amount lost from **one occurrence** | Asset Value × Exposure Factor |
| **ARO** | Annualized Rate of Occurrence | Number of times per year the risk is **expected to occur** | — |
| **ALE** | Annualized Loss Expectancy | Dollar amount expected to **lose per year** from this risk | SLE × ARO |

> 🔑 **ALE = SLE × ARO.** If a server worth $100K has a 20% exposure factor (SLE = $20K) and fails twice a year (ARO = 2), then ALE = $40K/year. If the control costs less than $40K → worth implementing.

## 6. Risk Register
- Documented living list that the organization has identified, along with the infrtomation needed to manage each one 
- Each row captures a defined set of rules and information for each risk
1. Unique risk ID - unique id to identify each risk 
2. Risk Description - decription about risk 
3. Risk Category - operational and finaancial, regulatory, cyber security etc/
4. Impact and Likelihood ratiinghs - chance of occuring and its iompact on business
5. Inherent risk score - Severity of the risk before any controls are applied 
6. Current mitigations or controls - Ideas to mitigate the risk's impact and likelihood 
7. Residual risk score - Severity of the risk aftr mitigations 
8. Treatment plan - Budget, deadlines and controls for the risk 
9. Risk owner - Name indiviual for the risk 
10. Review date and status - status of the risk 
