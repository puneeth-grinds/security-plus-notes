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
 
> Images bypass many security checks because traditional filters scan for executable files and scripts, not images.
 
| Vector | What it is | How attackers use it |
|--------|-----------|---------------------|
| **QR Codes (Quishing)** | Quick Response codes that encode URLs or data | Redirect users to malicious sites — victims scan without thinking |
| **Steganography** | Hiding malicious code or data **inside** an image file | Payload is invisible to the naked eye — file looks like a normal image |
| **Malicious CAPTCHAs** | Fake CAPTCHA challenges with embedded malicious links | User clicks "I'm not a robot" and unknowingly executes malicious code |
 
> 🔑 **Quishing = QR + Phishing.** Same pattern as smishing (SMS + phishing). If the exam says "scanned a code that led to a fake site" → quishing.
 
> 🔑 **Steganography** is the big exam word here — hiding data inside another file (usually an image). The image looks completely normal but carries a hidden payload.
 
> **Precaution:** Endpoint Detection and Response (EDR) tools to catch hidden commands and payloads.

## 3. Attachment-Based Vectors
 
> Malicious payload travels inside a file attached to an email, chat message, or download.
 
| Vector | What it is | How attackers use it |
|--------|-----------|---------------------|
| **Documents with Macros** | Small pieces of code embedded inside Microsoft Office files (Word, Excel) | User opens the document → macro runs automatically → malware executes |
| **RTF (Rich Text Format)** | Microsoft document format that supports embedded objects | Can embed objects and exploit vulnerabilities in document parsers |
| **PDFs** | Portable Document Format | Can contain phishing links, malicious JavaScript code, or embedded exploits |
 
**Precautions:**
 
| Control | What it does |
|---------|-------------|
| **Secure Email Gateway (SEG)** | Scans and filters malicious attachments before they reach users |
| **Sandboxing** | Opens suspicious attachments in an isolated environment to check behavior |
| **Disable macros by default** | Prevents auto-execution of embedded code in Office documents |
| **Keep PDF readers & OS patched** | Closes known vulnerabilities attackers exploit |
 
> 🔑 **"Enable macros to view this document"** = instant red flag on the exam. Legitimate documents don't require macros to be viewed. If a scenario describes this → malicious macro attack.
 
> 🔑 All three file types (Office, RTF, PDF) are **delivery** stage vectors in the threat lifecycle.

## 4. Browser-Based vectors
1. Browser Extensions 
- Little plugins that adds features
- A malicious extension can steal creds, inject ads or cryptominers

2. Javascript 
- the language that runs in one's browser to make pages interactive 
- Magecart attacks - Attackers inject a few lines of JS code in to a legitimate ecommerce site's checkout page and silently siphon every credit card numb er that gets types in 

3. Password managers
- If attacker can get into password manager, attacker can get all access to password 

4. Cookie
- Stealing a cooking is as good as stealing a pwd

5. Session token
- cryptographic token issued to login 
- User can by-pass MFA and also pwd if gets hands on this 
