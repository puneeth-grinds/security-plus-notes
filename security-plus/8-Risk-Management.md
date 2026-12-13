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

## 5. Risk Calculations 
- It is the quantitative side of risk analysis 
- Quantitative analysis helps us understand the cost of the risk to the cost of the control 

1. SLE - Single loss expectancy 
- The dollar amount expected to lose from a single occurance of the risk 
- Formula is: Asset factor * Exposure factor

2. Anualized Rate of occurance
- The number of times per year a risk is expected to occur 

3. Anualized Loss Exptectancy 
- The dollar amount that is expected to lose per year from this risk 
- Formual is: SLE * ARO
