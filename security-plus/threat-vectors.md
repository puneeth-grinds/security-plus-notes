# Domain 2 — Threat Vectors (22%)

| Term | Definition |
|------|-----------|
| **Threat Vector** | The means or pathway an attacker uses to deliver a malicious payload to a target (e.g. email, Bluetooth, USB, network) |

> 🔑 The exam tests **which vector** is being used in a scenario. Always ask: "how did the attack reach the target?"

---

## 1. Message-Based Vectors

> The most common way attackers start exploitation — through email and messaging platforms.

| Vector | What it is | Attack method | Precaution |
|--------|-----------|---------------|------------|
| **Email** | Most common attack vector overall | Malicious attachments or links disguised as trustworthy messages | Sandbox, Secure Email Gateways (SEG) |
| **SMS (Smishing)** | Short Message Service attacks | Fake payment alerts, fake delivery notifications | User awareness training |
| **RCS** | Rich Communication Services — modern SMS successor (supports images, read receipts) | Same as SMS but richer content makes fakes more convincing | User awareness training |
| **Instant Messaging** | Discord, Instagram, WhatsApp, etc. | Fake recruiters sending malicious files, malicious links | Restrict external messaging, block external file sharing |
| **Collaboration Tools** | Teams, Slack, Outlook | Attacker impersonates a legitimate colleague or partner | Restrict external access, verify identities |

> 🔑 **Smishing = SMS + Phishing.** If the exam says "text message with a malicious link" → smishing.

> 🔑 **Email is still #1 attack vector on the exam.** Secure Email Gateway (SEG) and sandboxing are the go-to technical controls for email threats.

> 🔑 Collaboration tools are dangerous because messages from inside the platform **look more trustworthy** than external emails — users let their guard down.

## 2. Image-Based Vectors
- Images are fantastic bypass method as they can by pass a lot of security checks 
- There are 3 types 
1. QR codes:
- Also called as Quick response code/ quishing 

2. embedded content inside images
- When an attacker hides malicious code or data inside an image file using a technique called stegnanography

3. Captcha
- Originally desgined to say its a human but hackers have made it embed malicious links when confirmed by users it executes

Use endpoiont detection tools to catch these commands etc. 
