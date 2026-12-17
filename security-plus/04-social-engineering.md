# Domain 2 — Social Engineering

| Term | Definition |
|------|-----------|
| **Social Engineering** | Manipulative strategy that exploits **human psychology**, not technical vulnerabilities, to gain unauthorized access |

> 🔑 Social engineering targets the **human layer** — the weakest link in any security system. No firewall or encryption can stop someone from willingly handing over their credentials.

---

## 1. Motivational Triggers

> Psychological techniques used to get a human to do something they shouldn't do.

| Trigger | How it works | Example |
|---------|-------------|---------|
| **Authority** | Attacker pretends to be someone higher in the hierarchy | "This is the CEO — I need you to wire this payment immediately" |
| **Urgency** | Time pressure causes people to act before thinking | "Your account will be locked in 10 minutes — click here now" |
| **Scarcity** | Creates fear of missing out — something is limited | "Only 5 spots left!", "One-time offer expires today" |
| **Social Proof** | Fake reviews, fake engagement makes the scam look legitimate | "10,000 people already signed up", fake 5-star reviews |
| **Fear** | Threatens consequences to paralyze rational thinking | Ransomware notes, fake virus scanners, sextortion emails |
| **Familiarity** | People trust and help those they like — social engineers are often the most charming people | Building rapport before making the request, using the target's name and personal details |

> 🔑 **Authority + Urgency** is the most common exam combo. "The CEO needs this done RIGHT NOW" = authority (CEO) + urgency (right now). Victims skip verification because of the pressure.

> 🔑 **Scarcity vs Urgency:** Urgency = **time is running out**. Scarcity = **supply is running out**. Both create pressure but from different angles. The exam may test the distinction.

> 🔑 If the exam describes a scenario and asks "which motivational trigger?" — look for the **psychological lever** being pulled, not the technical attack.

---

## 2. Impersonation

| Term | Definition |
|------|-----------|
| **Impersonation** | Attacker pretends to be another person, role, or trusted entity |
| **Pretexting** | The **backstory** an attacker creates to make their impersonation more believable |
| **Vishing** | Using **phone calls or voice** to perform social engineering (Voice + Phishing) |

> 🔑 **Pretexting ≠ Impersonation.** Impersonation is **who** they pretend to be. Pretexting is the **story** that makes it convincing. Example: impersonation = "I'm from IT support." Pretexting = "We detected unusual login activity on your account this morning and I need to verify your credentials."

> 🔑 **The phishing family:** Phishing (email), Smishing (SMS), Vishing (voice/phone), Quishing (QR code). All are social engineering — just different delivery channels.

**Precautions:**

| Control | What it does |
|---------|-------------|
| **Culture of verification** | Always verify identity before sharing info — call back on a known number |
| **Information disclosure policies** | Rules on what can/can't be shared over phone or email |
| **Security awareness training** | Teach employees to recognize social engineering attempts |

---

## 3. Phishing

| Term | Definition |
|------|-----------|
| **Phishing** | Fraudulent digital communication designed to deceive the target |

**Types of phishing (by targeting):**

| Type | Who it targets | Scale |
|------|---------------|-------|
| **Bulk Phishing** | Anyone — cast a wide net, hope a small percentage falls for it | Thousands+ |
| **Spear Phishing** | Specific individual or organization — personalized message | 10–100 people |
| **Whaling** | High-profile individuals — executives, board members, senior leadership | 1–5 people |
| **Business Email Compromise (BEC)** | Targets using email spoofing or account takeover to impersonate executives or vendors | Specific targets |

> 🔑 **Phishing → Spear Phishing → Whaling** = increasing specificity. Bulk = spray and pray. Spear = targeted. Whaling = targeting the big fish (C-suite). If the exam says "email personalized to the CFO" → **whaling**.

> 🔑 **BEC** is not just phishing — it involves **spoofing or taking over** a real email account. The attacker IS the CEO's email, not just pretending to be.

**Precautions:**

| Control | What it does |
|---------|-------------|
| **MFA** | Even if credentials are stolen, attacker can't log in without the second factor |
| **Link scanning** | Scan all email links before delivery |
| **DMARC, DKIM, SPF** | Email authentication protocols that prevent email spoofing |
| **Phishing simulation campaigns** | Run fake phishing attacks against your own employees to test and train them |

> 🔑 **DMARC + DKIM + SPF** = the email security trio. If the exam asks "how to prevent email spoofing?" → these three. They verify that an email actually came from the domain it claims to be from.

---

## 4. Phishing with Smartphones

| Type | Channel | How it works |
|------|---------|-------------|
| **Smishing** | SMS text message | Attacker sends a text that looks like it's from a trusted source (bank, delivery service) |
| **Vishing** | Phone call / voicemail | Attacker calls and impersonates someone trusted (IT, bank, government) |
| **Quishing** | QR codes | Malicious QR code redirects to a fake site or triggers a download |

**Precautions:**

| Control | What it does |
|---------|-------------|
| **User training** | Teach employees to recognize mobile-based phishing |
| **Never trust caller ID alone** | Caller ID can be spoofed — always verify by calling back on a known number |
| **Check destination URLs** | Before tapping a link, verify the URL matches what's expected |

> 🔑 **Complete phishing family recap:** Phishing (email) → Smishing (SMS) → Vishing (voice) → Quishing (QR). The attack is the same — only the **delivery channel** changes.

> 🔑 **Caller ID spoofing** = attacker makes the call appear to come from a legitimate number. If the exam says "caller ID showed the bank's real number but it was an attacker" → vishing with caller ID spoofing.

---

## 5. Deepfakes

| Term | Definition |
|------|-----------|
| **Deepfake** | AI-generated synthetic audio, video, or image of a trusted entity |

| Type | What it fakes |
|------|-------------|
| **Audio deepfake** | Clones someone's voice — used in vishing to sound like the CEO |
| **Video deepfake** | Generates realistic video of a person saying or doing things they never did |
| **Image deepfake** | Creates fake photos of real people |

**Precautions — procedural, not technical:**

| Control | What it does |
|---------|-------------|
| **Out-of-band verification** | Verify through a **different channel** — got a video call from "the CEO"? Call them on their known phone number |
| **Challenge-response procedures** | Use pre-agreed **code words or secret phrases** to verify identity |
| **Employee training** | Teach staff that audio and video can now be faked convincingly |

> 🔑 **Deepfake precautions are procedural, not technical** — you can't firewall a fake voice. The fix is **out-of-band verification**: confirm through a completely different channel than the one the request came from.

> 🔑 If the exam says "CEO called requesting an urgent wire transfer and the voice sounded exactly right" → suspect **audio deepfake** + **vishing**. Verify via a separate channel before acting.

---

## 6. Tailgating & Piggybacking

**Key distinction:**

| Attack | How it works |
|--------|-------------|
| **Tailgating** | Attacker follows an authorized person through a secured door **without their knowledge** — e.g., catching the door before it closes |
| **Piggybacking** | Same concept, but the authorized person **knowingly allows** the unauthorized person through — e.g., holding the door open out of politeness |

**What the attacker can do once inside:**
- Plug in a **rogue device** (rogue access point, network tap)
- Perform **USB drops** — leave infected USB drives for employees to pick up
- Access restricted areas, servers, or sensitive documents physically

**Precautions:**

| Control | What it does |
|---------|-------------|
| **Access control vestibule (mantrap)** | Small room with **two interlocking doors** — only one opens at a time, so only one person passes through |
| **Layered physical controls** | Badge readers + security cameras + security guards working together |
| **Security awareness training** | Train employees to **never hold doors** and to challenge unknown individuals |
| **Visitor policies** | Require sign-in, escorts, and visible badges for all non-employees |

> 🔑 **Tailgating = without knowledge, Piggybacking = with consent.** The exam tests this distinction. If the scenario says "an employee held the door open for someone" → **piggybacking**. If it says "someone slipped in behind an employee" → **tailgating**.

> 🔑 The #1 physical control for tailgating is the **access control vestibule (mantrap)** — it physically prevents two people from passing through at once.

---

## 7. Shoulder Surfing

Observing a target's screen, keyboard, or device to capture **credentials, PINs, or sensitive data** — no technical exploit needed, just line of sight.

**Types of shoulder surfing:**

| Type | Description |
|------|-------------|
| **In-person** | Watching someone type a password at a coffee shop, airport, or public space |
| **Workplace** | Observing screens in the office to see strategic plans, payroll data, credentials, or confidential documents |
| **Long-distance** | Using **advanced cameras, binoculars, or telescopic lenses** to read screens or keystrokes from far away |

**Precautions:**

| Control | What it does |
|---------|-------------|
| **Privacy filters (screen filters)** | Physical film on the screen that **narrows the viewing angle** — only the person directly in front can see the display |
| **Situational awareness** | Be conscious of surroundings before entering sensitive information in public |
| **Shielded keypads** | Cover the keypad when entering PINs at ATMs or door locks |
| **MFA (Multi-Factor Authentication)** | Even if the password is observed, the attacker still needs the second factor |
| **Auto-lock screens** | Automatically lock the screen after a short idle period so unattended devices aren't exposed |

> 🔑 **Privacy filter = physical control** against shoulder surfing. If the exam asks "which control prevents visual observation of a screen" → **privacy screen/filter**.

> 🔑 Shoulder surfing is a **human-based / physical attack** — no malware, no network access. The fix is **awareness + physical controls**, not firewalls or antivirus.