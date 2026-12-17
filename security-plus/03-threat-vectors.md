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

## 4. Browser-Based Vectors
 
| Vector | What it is | How attackers exploit it |
|--------|-----------|------------------------|
| **Browser Extensions** | Plugins that add features to the browser | Malicious extensions can steal credentials, inject ads, or run cryptominers |
| **JavaScript Attacks** | JS runs in the browser to make pages interactive | Attackers inject malicious JS into legitimate sites to steal data |
| **Password Managers** | Store all credentials in one vault | If attacker compromises the vault → access to everything |
| **Cookie Theft** | Cookies store session/authentication data | Stealing a cookie = stealing a login session, no password needed |
| **Session Token Hijacking** | Cryptographic token issued after login | Stealing a session token **bypasses both password AND MFA** — attacker is already "logged in" |
 
| Key Term | Definition |
|----------|-----------|
| **Magecart Attack** | Injecting a few lines of JS into a legitimate e-commerce checkout page to silently steal every credit card number typed in |
 
> 🔑 **Session token > Cookie > Password** in terms of attacker value. A stolen session token bypasses **everything** — password, MFA, all of it. The attacker gets a fully authenticated session.
 
> 🔑 **Magecart** is the exam keyword for JS-based credit card skimming on checkout pages. If the exam says "malicious script on e-commerce checkout stealing card numbers" → Magecart.

## 5. Network-Based Vectors 

> Compromising a single network device can give attackers visibility into or control over enormous amounts of traffic.
 
| Target | Examples |
|--------|---------|
| **Infrastructure Devices** | Routers, Switches, Firewalls, Load Balancers, Wireless Controllers, VPN Concentrators |
| **Virtualized Devices** | Virtual Machines, Virtual Switches, Virtual Firewalls, Hypervisors, Container Hosts |
| **Session Keys** | Cryptographic keys used by TLS, SSH, and other protocols to encrypt active sessions |
 
> 🔑 **Hypervisor compromise is the worst-case scenario** — the hypervisor controls ALL virtual machines on the host. Compromise one hypervisor = compromise every VM running on it.
 
> 🔑 **Session keys vs Session tokens:** Session **token** = proves who you are (authentication, browser-based). Session **key** = encrypts the data in transit (TLS/SSH, network-based). Both are valuable to attackers but for different reasons — tokens steal identity, keys steal data.
 
> 🔑 Network devices are high-value targets because they sit **between** everything. One compromised router = visibility into all traffic passing through it.

## 6. Remote Access Vectors
 
> How an outsider gets a way into an enterprise network remotely.
 
| Vector | What it is | Risk |
|--------|-----------|------|
| **RDP (Remote Desktop Protocol)** | Gives a remote user a full graphical session on a Windows machine (port 3389) | Never expose RDP directly to the internet — restrict access via IP allowlists and VPN |
| **VNC (Virtual Network Computing)** | Similar to RDP but cross-platform — works on Windows, Mac, and Linux | Same risks as RDP — must be restricted and encrypted |
| **VPN (Virtual Private Network)** | Encrypts traffic between a remote endpoint and the corporate network — remote users act as if they're inside the perimeter | Patch VPN appliances within hours of a vulnerability disclosure — VPNs are top targets |
 
> 🔑 **RDP exposed to the internet = exam red flag.** It's one of the most exploited attack vectors. If the exam says "port 3389 open to the internet" → major vulnerability.
 
> 🔑 **VPN ≠ Zero Trust.** Remember from Domain 1 — VPN puts you "inside the perimeter" which is the old trust model. Zero Trust says never trust VPN traffic by default either

## 7. Endpoint-Based Vectors
 
> Any device that sits at the edge of the network — where users interact with data.
 
| Endpoint | What it is | Risk |
|----------|-----------|------|
| **Mobile Devices** | Smartphones and their apps | SMS/QR phishing (smishing, quishing), malicious apps |
| **Workstations** | Laptops and desktops | RDP exploitation, malware, unauthorized access |
| **Servers** | Host applications and data | Compromised server = customer data, application control |
| **Tablets** | Mobile device / workstation hybrid | Can become pivot points into the network |
| **Trusted Devices** | Devices registered to a user's identity | Attacker with a trusted device bypasses device-based security checks entirely |
 
**Attack techniques using endpoints:**
 
| Technique | What it means |
|-----------|-------------|
| **Built-in Tools** | Using tools already on the system (PowerShell, cmd, WMI) for malicious purposes |
| **Living off the Land (LotL)** | Using built-in or legitimately installed binaries to carry out malicious actions — no malware to detect |
 
> 🔑 **Living off the Land (LotL)** is a critical exam concept. The attacker installs **nothing** — they use tools already on the system (PowerShell, cmd, WMI). This makes detection extremely hard because the tools are legitimate.
 
> 🔑 If the exam says "attacker used PowerShell to exfiltrate data without installing any software" → **Living off the Land**.

## 8. Supply Chain Vectors
 
> Attacker compromises a **trusted third party** as a way to get into the real target. You didn't get hacked — your vendor did, and it spread to you.
 
| Vector | What they are | Why they're dangerous |
|--------|--------------|---------------------|
| **Third-Party Providers** | Vendors or contractors with access to your systems | Trusted access = attacker inherits that trust |
| **Managed Service Providers (MSPs)** | Companies that manage IT, security, or cloud services for customers | One compromised MSP = access to ALL their customers |
| **Logistics Providers** | Handle shipping, receiving, and delivery | Have sensitive data on what is moving where |
| **SaaS Providers** | Run cloud-hosted applications shared by thousands of customers | One compromised SaaS app = all tenants affected |
 
> 🔑 **Supply chain = you're only as secure as your weakest vendor.** The attacker doesn't hack YOU — they hack someone you trust, and ride that trust into your network.
 
> 🔑 **MSP compromise is the exam favorite** — one MSP breach can cascade to hundreds of organizations simultaneously. If the exam says "attacker compromised a third-party IT provider to reach multiple companies" → supply chain attack via MSP.

## 9. External Media Vectors

> The oldest threat vector in cybersecurity — malicious USB drives and external media devices.
 
| Vector | What it is | How it works |
|--------|-----------|-------------|
| **Classic Malware-on-USB** | USB drive containing malicious files | User plugs it in, files execute or autorun triggers malware |
| **BadUSB / HID Spoofing** | USB device that presents itself as a keyboard (Human Interface Device) | Once plugged in, it types and executes commands automatically — the system thinks it's a keyboard |
| **USB Drop Attack** | Attacker leaves a USB drive in a public area, labeled with something that triggers curiosity (e.g. "Payroll Q4") | Exploits human curiosity — victim plugs it in to see what's on it |
| **Juice Jacking** | Attacker modifies a public USB charging port to deliver malware or steal data | Any device plugged in to charge can be compromised or have data exfiltrated |
| **Data Exfiltration via Removable Media** | Insider copies sensitive data to a USB drive | Intentional (insider threat) or accidental (unintentional data leak) |
 
> 🔑 **BadUSB / HID spoofing** is the tricky exam concept — it's NOT a storage device, it **pretends to be a keyboard** and types malicious commands faster than any human could. The system has no reason to block it because keyboards are trusted input devices.
 
> 🔑 **Juice Jacking** = public USB charging port. If the exam says "employee charged their phone at an airport kiosk and malware was installed" → juice jacking. Use a **charge-only cable** or a **USB data blocker** to prevent it.
 
> 🔑 **USB drop attack** = social engineering + external media. It exploits **curiosity**, not technical vulnerabilities.

## 10. Human-Based vectors 

> Threat vectors that exploit **people**, not technology.
 
| Vector | What it is | How it works |
|--------|-----------|-------------|
| **Impersonation** | Attacker pretends to be a trusted person (IT support, executive, vendor) | Exploits trust to gain access or information |
| **Contractor-Based** | Compromising a contractor's device or credentials | Contractors have legitimate access but weaker security controls than full employees |
| **Visitor-Based** | Exploiting physical access once inside a facility | Tailgating (following someone through a secure door), shoulder surfing, planting devices |
| **Biometric-Based** | Spoofing or stealing biometric data (fingerprints, facial recognition) | Unlike passwords, **biometrics can't be reset** — once compromised, compromised forever |
| **Watering Hole Attack** | Attacker compromises a website the target group is known to visit | Attacker **waits for the target to come to them** instead of going to the target directly |
 
> 🔑 **Biometrics can't be reset** — this is the critical exam point. You can change a password, revoke a token, but you can't change your fingerprint. If biometric data is stolen, it's permanently compromised.
 
> 🔑 **Watering hole** = the attacker doesn't go to the victim, the **victim comes to the attacker**. Think of a predator waiting at a watering hole in the wild. If the exam says "attacker compromised a popular industry forum that employees frequently visit" → watering hole attack.
 
> 🔑 **Tailgating** = following an authorized person through a secure door without scanning your own badge. It's a **visitor/physical** vector, not a technical one.


## 11. IoT-Based Vectors 

> Connected devices that are not traditional computers but still talk to the network — often with weak or no security.
 
| Vector | What it is | Why attackers target it |
|--------|-----------|----------------------|
| **Cameras** | IP cameras, digital video recorders (DVRs) | Often have default credentials, unpatched firmware, and are always online |
| **Sensors** | Measure physical data (motion, pressure, temperature) | Communicate using weakly secured protocols over the internet |
| **Printers** | Network-connected printers and multifunction devices | May contain cached credentials, stored documents, and provide network access |
 
> 🔑 IoT devices are dangerous because they're **often forgotten** — no one patches the office printer or updates the security camera firmware. They become easy entry points into the network.
 
> 🔑 **Default credentials** on IoT devices is the #1 exam concern. Many IoT devices ship with admin/admin or similar — if not changed, attackers walk right in.

## 12. OT (Operational Technology) Vectors
 
> Systems that control physical processes — when these go down, the impact is **real-world** (power outages, water contamination, factory shutdowns).
 
| System | What it is | Role |
|--------|-----------|------|
| **ICS (Industrial Control Systems)** | Broad term for hardware and software that monitor and control industrial processes | The umbrella term — ICS covers everything below |
| **PLCs (Programmable Logic Controllers)** | Small dedicated computers that physically control things — open valves, start motors, regulate temperature | The hands — they do the actual physical work |
| **SCADA (Supervisory Control and Data Acquisition)** | Supervisory system that monitors and controls underlying ICS/PLC devices from a central location | The brain — it supervises all the PLCs and sensors |
 
> 🔑 **Hierarchy: SCADA → ICS → PLCs.** SCADA supervises, ICS is the broad category, PLCs are the individual controllers doing physical work. Compromising SCADA = control over the entire operation.
 
> 🔑 **OT attacks = nation-state / war** on the exam. If a scenario describes attacking a power grid, water treatment plant, or factory → think OT vector + nation-state actor.
 
> 🔑 **IoT vs OT:** IoT = smart office/consumer devices (cameras, printers). OT = industrial systems that control physical processes (power plants, factories). OT impact is **life-safety level**.

## 13. Physical Vectors
 
> Physical protections that safeguard digital security systems — if someone can physically touch it, they can compromise it.
 
| Vector | What it is | Risk |
|--------|-----------|------|
| **Lock and Key** | Mechanical locks protecting server rooms, cabinets, etc. | Can be picked, bumped, or bypassed relatively easily |
| **Access Vestibules (Mantraps)** | A two-door system — person enters door 1, it locks behind them, then door 2 opens | Prevents tailgating — only one person can pass through at a time |
| **Access Passes** | Employee badges, smart cards, proximity tokens | Attackers can **clone** badges and tokens to gain unauthorized physical access |
 
> 🔑 **Mantrap / Access vestibule** = the exam's answer to **preventing tailgating**. If the exam asks "which physical control prevents unauthorized people from following employees through a secure door?" → access vestibule / mantrap.
 
> 🔑 **Badge cloning** is a real threat — attackers use devices to copy the signal from proximity cards. Mitigation: use **encrypted smart cards** instead of basic proximity cards.

## 14. Signal-Based Vectors
 
> Wireless paths an attacker uses to reach a device or network **without ever plugging in a cable**.
 
| Vector | What it is | Attack methods |
|--------|-----------|---------------|
| **Bluetooth** | Short-range wireless (headsets, fitness devices, keyboards) | Injection attacks, eavesdropping, unauthorized pairing |
| **Radio Frequency (RF)** | Broad category — Wi-Fi, satellite, radio communications | Eavesdropping, jamming (drowning out signals), replay attacks |
| **NFC (Near-Field Communication)** | Extremely short range (~1-2 inches) — contactless payments, tap-to-enter | Data interception, relay attacks (extending the signal range remotely) |
 
> 🔑 **Jamming** = flooding a frequency with noise so legitimate signals can't get through. This is an **availability** attack — the system still works, but nobody can reach it.
 
> 🔑 **Replay attack** = capturing a legitimate wireless transmission and re-sending it later to trick the system. If the exam says "attacker recorded a signal and played it back" → replay attack.
 
> 🔑 **NFC's short range doesn't mean it's safe** — attackers use relay devices to extend the range and intercept contactless payments from a distance.
 


