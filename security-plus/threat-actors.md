
Domain 2 threat actors
 · MD


# Domain 2 — Threats, Vulnerabilities & Mitigations (22%)
 
---
 
## 1. Threat Actors
 
| Term | Definition |
|------|-----------|
| **Threat Actor** | Any individual or entity responsible for actions that can harm an organization's security or data |
 
> 🔑 Understanding a threat actor's **motivation** tells you what they're after, what they'll likely exploit, and what they'll do post-attack.
 
---
 
## 2. Threat Actor Motivations
 
| Motivation | What it means | Exam keyword |
|-----------|--------------|--------------|
| **Financial Gain** | Encrypt files, demand crypto ransom | Ransomware, credit card theft |
| **Influence Operations** | Shape public opinion, push a narrative | Disinformation, fake news campaigns |
| **IP Theft** | Steal blueprints, source code, trade secrets | Corporate espionage, competitor advantage |
| **Notoriety** | Bragging rights, reputation in hacker circles | Script kiddies, entry-level attackers |
| **Espionage** | Quietly gather intel for strategic advantage, usually for a government | APTs, state-sponsored |
| **Fear & Chaos** | Create panic among society and organizations | Cyberterrorism |
| **Extortion** | Beyond encrypting — threaten to leak stolen data publicly | Double extortion ransomware |
| **Curiosity** | Exploring technology, testing boundaries | Often unintentional damage |
| **Revenge** | Intentionally exploiting systems out of personal grudge | Disgruntled insiders |
| **Ideological** | Hacktivists — driven by beliefs, not money | Website defacement, DDoS for a cause |
| **Political** | Like ideological but targeting a specific government or party | Election interference, government leaks |
| **Ethical** | Believe their hacking serves a moral purpose | Whistleblower-style leaks |
| **War** | Nation-on-nation cyber operations | Critical infrastructure attacks |
 
 ---

## 3. Threat Actor Attributes
 
> Attributes help differentiate **what type** of threat actor you're dealing with and **what they're capable of**.
 
| Attribute | What it measures | Key distinction |
|-----------|-----------------|-----------------|
| **Internal vs External** | Whether the actor is inside or outside the organization | Internal = already has network access and some rights. External = must find a way in first |
| **Resources & Funding** | Money, people, time, and infrastructure at their disposal | Nation-state = massive resources. Script kiddie = minimal |
| **Sophistication & Capability** | How technically advanced they are | Custom zero-days = high sophistication. Using downloaded tools = low |
 
> 🔑 **Internal threat actors are dangerous because they bypass perimeter security entirely** — they already have credentials and insider knowledge. The exam loves pairing "disgruntled employee" with internal + revenge.
 
> 🔑 Attributes stack together to profile an actor: a **nation-state** = external + high resources + high sophistication. A **script kiddie** = external + low resources + low sophistication. An **insider threat** = internal + low/mid resources + varies.
 
---

## 4. Types of Threat Actors
 
### 4.1 Unskilled Attackers (Script Kiddies)
 
| Attribute | Value |
|-----------|-------|
| **Sophistication** | Low — bottom of the scale |
| **Resources** | Low — uses freely available tools |
| **Position** | External |
| **Key trait** | No real technical knowledge — relies on pre-built tools and scripts made by others |
| **Common attacks** | DDoS, running downloaded exploit kits |
| **Motivation** | Notoriety, thrill of disruption |
 
> 🔑 Low skill ≠ no damage — a DDoS from a downloaded tool can still take down a site. If the exam says "uses pre-made tools with little understanding" → **unskilled attacker / script kiddie**.
 
---

### 4.2 Hacktivists
 
| Attribute | Value |
|-----------|-------|
| **Sophistication** | Low to Medium |
| **Resources** | Low to Medium — often operate in groups |
| **Position** | External |
| **Key trait** | Uses tech to promote a political, social, or ideological cause — NOT for personal gain or profit |
| **Motivation** | Ideological, Political |
 
**Common hacktivist methods:**
 
| Method | What it does |
|--------|-------------|
| **Website Defacement** | Break into a web page, post a political message, manifesto, or mocking content |
| **DDoS** | Overwhelm a target's systems so legitimate users can't get in |
| **Doxing** | Collect and expose private information about an individual |
| **Data Leak** | Steal and publicly publish private organizational data to embarrass or pressure the target |
 
> 🔑 **Doxing vs Data Leak:** Doxing targets **personal info** (home address, phone, real identity). Data leak is broader — dumping **organizational data** (emails, documents, financials). Both are hacktivist favorites.
 
> 🔑 If the exam says "group motivated by a cause, not money" → **hacktivist**.

### 4.3 Organized Crime (Crime Syndicates)
 
| Attribute | Value |
|-----------|-------|
| **Sophistication** | High — well-structured operations |
| **Resources** | High — significant funding and infrastructure |
| **Position** | External |
| **Key trait** | Run like a business — dedicated roles (malware developers, recruiters, money launderers). Target big payoff with low risk |
| **Motivation** | Financial Gain |
 
> 🔑 **Organized crime = money, always.** They operate like a company: developers build the malware, operators deploy it, negotiators handle ransom payments. If the exam says "well-funded group with specialized roles targeting financial gain" → **organized crime / crime syndicate**.

### 4.4 Nation-State Actors
- Dangerous group of actors 
- A group or indiviual who are sponsored by government to do the job
- False Flag Attack: Attacker makes it looks like someone else did it 
- Top of the sophistication with advanced capability 

**ADVANCED PERSISTENT THREAT** (APT)
- A prolonged and targeted cyber attack where the intruder gains unauthorized access to a network and remains undetected for a period of time 
- It motivates long term attack behalf of the government 