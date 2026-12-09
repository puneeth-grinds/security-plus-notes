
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
| Attribute | Value |
|-----------|-------|
| **Sophistication** | Highest — top of the scale, custom zero-days, advanced tooling |
| **Resources** | Highest — government-backed funding and infrastructure |
| **Position** | External |
| **Key trait** | Sponsored by a government to conduct cyber operations. Most dangerous threat actor category |
| **Motivation** | Espionage, War, IP Theft |
 
| Key Term | Definition |
|----------|-----------|
| **APT (Advanced Persistent Threat)** | A prolonged, targeted attack where the intruder gains unauthorized access and **remains undetected** for an extended period. Long-term objective on behalf of a government |
| **False Flag Attack** | Attacker deliberately makes it look like **someone else** did it — misdirects attribution |
 
> 🔑 **APT = nation-state's signature move.** The word "persistent" is the giveaway — they get in and **stay** quietly for months/years, stealing data. If the exam says "undetected for months" or "long-term covert access" → **APT → nation-state**.
 
> 🔑 **False flag** is unique to nation-states on the exam. If an attack is designed to frame another country or group → think nation-state using a false flag.
 
---
> Names to know: APT29(Russia), APT41(China), The Lazarus Group (North Korea)

### 4.5 Insider Threats
 
| Attribute | Value |
|-----------|-------|
| **Sophistication** | Varies — but even low-skill insiders with technical knowledge can escalate privileges |
| **Resources** | Low to Medium — but they already have access, which is the biggest resource |
| **Position** | **Internal** — badge, credentials, and existing system access |
| **Key trait** | Bypass perimeter security entirely. Even with low access, a skilled insider can escalate privileges and cause significant damage |
| **Motivation** | Revenge, Financial Gain, Curiosity |
 
**What insiders can do:**
 
| Action | Impact |
|--------|--------|
| **Privilege escalation** | Use technical knowledge to gain higher access than authorized |
| **Install backdoors** | Create hidden entry points for future access or for external attackers |
| **Sell credentials** | Share passwords or creds on the dark web |
 
> 🔑 **Insider threats are the hardest to detect** — they already have legitimate access, so their activity blends in with normal work. The exam pairs "employee with badge" or "contractor with access" + malicious action → **insider threat**.
 
> 🔑 Don't confuse insider threat with **negligent insider**. Malicious insider = intentional harm. Negligent insider = accidental (clicks phishing link, misconfigures a server). Both are insider threats but with different intent.

### 4.6 Competitors
| Attribute | Value |
|-----------|-------|
| **Sophistication** | Medium to High |
| **Resources** | Medium to High — can afford to hire professionals |
| **Position** | External |
| **Key trait** | Another business in the same industry engaging in espionage for unfair competitive advantage — **industrial espionage** |
| **Motivation** | IP Theft, Espionage |
 
| Key Term | Definition |
|----------|-----------|
| **Industrial Espionage** | Spying on a competitor to steal trade secrets, blueprints, or strategies |
| **Hack-for-Hire** | Hiring a third-party attacker to hack the competitor on your behalf |
| **Lateral Movement** | After gaining initial foothold (e.g. phishing a key employee), attacker moves across the network to reach valuable targets |
 
> 🔑 If the exam says "rival company steals trade secrets" or "hired attacker targets a competitor" → **competitor + industrial espionage**. Don't confuse with nation-state espionage — competitor is business vs business, nation-state is government vs government/business.
 
---
### 4.7 Accidental/Unintentional 
| Attribute | Value |
|-----------|-------|
| **Sophistication** | N/A — no malicious intent |
| **Resources** | N/A |
| **Position** | **Internal** — well-meaning employees |
| **Key trait** | Mistakes by legitimate users can cause MORE damage than malicious attackers |
| **Motivation** | None — accidental |
 
**Common accidental threats:**
 
| Threat | What happens |
|--------|-------------|
| **Misconfigurations** | Cloud storage accidentally left public, open firewall rules, wrong permissions |
| **Lost / Stolen Devices** | Unencrypted devices get compromised when lost or stolen |
| **Shadow IT** | Devices, software, or services used inside the org **without IT/security team knowledge or approval** |
| **Falling for Phishing** | Employee enters credentials on a fake page or clicks a malicious link |
| **Accidental Data Exposure** | Sending data to the wrong recipient, misconfigured sharing settings |
| **Credential / Code Leaks** | API keys pushed to public repos — scraped by bots within seconds |
 
> 🔑 **Shadow IT** is a big exam topic — it's not malware or hacking, it's employees using unapproved tools (personal Dropbox, random SaaS apps) that IT can't monitor or secure.
 
> 🔑 **Accidental threats often cause more damage than malicious ones** because they're widespread and hard to prevent with technical controls alone. The fix = **security awareness training** (human layer).
 
---

### 4.8 Threat lifecycle 
> The stages a cyber threat moves through — from the moment an attacker picks a target until they achieve their objective.
 
| Stage | What happens | Example |
|-------|-------------|---------|
| **1. Reconnaissance** | Attacker gathers information about the target | Scanning ports, OSINT, social media research |
| **2. Weaponization** | Uses recon info to develop a tool or code to exploit the target | Building a malicious PDF, crafting a phishing email |
| **3. Delivery** | Getting the weaponized payload to the target | Email attachment, compromised website, USB drop |
| **4. Exploitation** | Payload triggers — attacker gets code execution | Malware runs, vulnerability exploited |
| **5. Action on Objective** | Attacker achieves their goal | Data theft, ransomware deployment, espionage |
 
> 🔑 **Know the order:** Recon → Weaponize → Deliver → Exploit → Act. The exam may describe a scenario and ask "which stage is the attacker in?"
 
> 🔑 **Defenders want to break the chain as early as possible.** Catching recon (stage 1) is better than catching exploitation (stage 4). Each stage depends on the previous one succeeding.

### 4.9 Threat feed and intelligence sources
| Term | Definition |
|------|-----------|
| **Threat Feed** | A continuously updated stream of indicators (IPs, domains, file hashes) that defenders use to detect malicious activity |
| **Intelligence Sources** | Broader information pools that track threat actors, campaigns, and trends to predict what may be coming next |
 
> 🔑 Threat feed = **real-time data** (block this IP now). Intelligence source = **strategic context** (this group is targeting healthcare this quarter).
 
