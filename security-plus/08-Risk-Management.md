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

---

## 6. Risk Register

A **documented, living list** of all identified risks and the information needed to manage each one. Each row captures:

| Field | What it records |
|-------|----------------|
| **Unique Risk ID** | Identifier for tracking |
| **Risk Description** | What the risk is |
| **Risk Category** | Operational, financial, regulatory, cybersecurity, etc. |
| **Impact & Likelihood Ratings** | Chance of occurring and business impact |
| **Inherent Risk Score** | Severity **before** any controls are applied |
| **Current Mitigations / Controls** | What's already in place to reduce the risk |
| **Residual Risk Score** | Severity **after** mitigations are applied |
| **Treatment Plan** | Budget, deadlines, and planned controls |
| **Risk Owner** | Named individual accountable for the risk |
| **Review Date & Status** | Current status and next review date |

> 🔑 **Inherent risk = before controls. Residual risk = after controls.** The goal is to bring residual risk down to an acceptable level.

> 🔑 **Risk register is a living document** — it gets updated as risks change, new risks appear, or controls are implemented.

---

## 7. Risk Treatment Strategies

What the organization does once a risk is fully analyzed.

| Strategy | What it means | Example |
|----------|--------------|---------|
| **Transfer** | Shift the **financial impact** to a third party | Buying insurance. Note: transfers the cost, but the **underlying threat still exists** |
| **Accept** | Acknowledge the risk exists and **do nothing** about it | Risk is too low to justify the cost of mitigation |
| **Avoid** | **Change the plan or activity** to eliminate the risk entirely | When risk is so high that no mitigation or transfer can bring it to acceptable levels |
| **Mitigate** | Take action to **reduce the likelihood and/or impact** | Applying patches, adding firewalls, training employees |

### Acceptance Subtypes

| Type | Detail |
|------|--------|
| **Exemption** | Excludes a party from a rule **entirely** |
| **Exception** | Allows a party to deviate from a rule **under defined conditions** |
| **Silent acceptance** | Accepts the risk **without informing anyone** — risky and not recommended |

> 🔑 **Transfer ≠ eliminate.** Insurance transfers the financial burden, but the threat is still there. The exam loves this distinction.

> 🔑 **Exemption vs Exception:** Exemption = rule doesn't apply at all. Exception = rule applies but with approved deviations.

---

## 8. Risk Appetite and Tolerance

- **Risk Appetite** = the amount and type of risk an org is **willing to accept** based on its objectives
- **Risk Tolerance** = the operational **threshold** that defines when a risk has crossed the line and **demands action**

### Appetite Types

| Type | Approach |
|------|----------|
| **Expansionary** | Willing to take on **more risk** for the chance at higher returns |
| **Conservative** | Deliberately keeps risk **low**, even at the cost of slower growth |
| **Neutral / Balanced** | Strikes a **balance** between risk-taking and caution |

> 🔑 **Appetite = how much risk we WANT to take. Tolerance = the line where we MUST act.** Appetite is strategic (set by leadership); tolerance is the operational limit.

> 🔑 **Exam example:** A startup (expansionary) accepts more risk than a bank (conservative). Both have tolerance thresholds that trigger action when crossed.