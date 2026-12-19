# Domain 2 - Application Attacks

An application attack targets the **input handling** or the **credential mechanism** of an application, rather than the underlying network or OS layer.

## 1. SQL Injection

An attack where the attacker exploits poor input handling by submitting malicious input that the database then executes as a query.

- **SQL** = Structured Query Language, the language used to talk to a database.

| Type | How it works |
|---|---|
| **Error-based** | Attacker sends broken SQL so the database returns a **verbose error message** that leaks information |
| **Blind** | Attacker asks the database **true/false questions** and infers answers from how the application behaves |

### Preventions

| Control | How it helps |
|---|---|
| **Parameterized queries** | Developer writes the SQL with placeholders and passes user input **separately**, so input is never run as code |
| **Input validation / sanitization** | Reject or escape characters that should not appear in the field (e.g. a username) |
| **WAF** (Web Application Firewall) | Detects SQL injection patterns and blocks the request |

🔑 **Parameterized queries are the BEST fix**, because they remove the problem at the code level. A WAF is a compensating control.

> **Exam tip:** Verbose database errors shown to the user point to error-based SQL injection. Fix the code with parameterized queries; input validation and a WAF support it.

## 2. Command and Code Injection Attacks

Like SQL injection, the application takes user input **without sanitization**, and the input is executed on the underlying infrastructure.

| Attack | How it works |
|---|---|
| **OS command injection** | Attacker runs commands of their choice on the **underlying operating system** |
| **LDAP injection** | LDAP is the protocol used to manage directory services such as **Active Directory**. Attacker injects boolean logic to pull out usernames and passwords |
| **XML injection** | XML is used by many web apps to exchange data. If the app parses user-supplied XML, the attacker can abuse it (see below) |

### XML injection types

| Type | How it works |
|---|---|
| **XXE** (XML External Entity) | Attacker submits XML that references an **external or local file**, or an internal resource, so the parser reads it and leaks it |
| **XML bomb** | XML with **nested entities** that expand **exponentially** when parsed, exhausting resources (a DoS) |

🔑 Prevention for all of these is the same: **input validation and sanitization**, so user input is never treated as a command or query.

> **Exam tip:** "Local file contents returned through an XML parser" points to XXE. "Small XML file crashes the server" points to an XML bomb. "Directory or Active Directory queries manipulated" points to LDAP injection.

## 3. Cross-Site Scripting (XSS)

An attacker injects a malicious script, usually **JavaScript**, into a trusted web page. It then runs in the victim's browser, where it can **steal cookies** or show a **fake login page** to harvest credentials.

| Type | How it works |
|---|---|
| **Reflected** | Script is included in a request, often in a **URL parameter**. The site reflects the input straight back without sanitizing it. A one-way trip: **not stored** on the server |
| **Stored** (persistent) | Attacker submits the script into a field the site **saves in its database**, and it runs for every visitor who loads that content |
| **DOM-based** | Happens **client-side**. The DOM is the page structure the browser builds when it loads the HTML. The page reads data from the **URL or local storage** and writes it into the page without sanitizing it |

### Preventions

| Control | How it helps |
|---|---|
| **Output encoding** | Encode dangerous characters when user data is written into the page, so they display as text instead of running |
| **Input validation** | Reject dangerous characters in user input |
| **CSP** (Content Security Policy header) | Tells the browser to run scripts only from specific approved sources |
| **HttpOnly and Secure cookie flags** | HttpOnly stops JavaScript from reading the cookie. Secure sends it only over HTTPS |

🔑 Reflected = the payload sits in the **link** the victim clicks. Stored = the payload sits in the **database**. DOM-based = the payload never touches the server.

> **Exam tip:** "Victim clicked a crafted link" points to reflected XSS. "Malicious comment shown to every visitor" points to stored XSS. The core fix is **output encoding**; CSP and HttpOnly limit the damage.

## 4. Buffer Overflow

Happens when a program writes **more data to a memory buffer than the buffer was designed to hold**, spilling into adjacent memory.

| Memory region | What it holds | How the attack works |
|---|---|---|
| **Stack** | Local variables and function **return addresses** | Attacker overwrites the **return address** so it points to attacker-controlled code. This is called **smashing the stack** |
| **Heap** | **Dynamic allocations**, memory requested at runtime | Attacker overflows a heap buffer, overwrites the **adjacent** buffer, and redirects execution to code of their choosing |

- **Shellcode:** the attacker's payload, which opens a **shell** (command access). It is the goal of the attack from the beginning.

### Preventions

| Control | How it helps |
|---|---|
| **Safe coding practices** | Modern languages perform **bounds checking** automatically |
| **Stack canary** | A known random value placed **between the buffer and the return address**. If an overflow changes it, the program detects this and stops |
| **DEP** (Data Execution Prevention) | Marks memory regions as **non-executable**, so injected shellcode cannot run |
| **ASLR** (Address Space Layout Randomization) | **Randomizes** where program code and data sit in memory, so the attacker cannot predict the address to jump to |

🔑 Stack = **return address** overwritten. Heap = **adjacent buffer** overwritten. Canary **detects**, DEP **blocks execution**, ASLR **hides locations**.

> **Exam tip:** "Randomized memory locations" points to ASLR. "Memory marked non-executable" points to DEP. "Known value checked before a function returns" points to a stack canary.

## 5. Replay Attacks

An attacker **captures legitimate authentication or session data** travelling across the network, then comes back later and **reuses it** to gain access or exploit the system.

| Type | How it works |
|---|---|
| **Session replay** | Attacker captures a valid **session token** and impersonates the authenticated user |
| **Credential replay** | Attacker captures a user's login credentials and **replays them later** to impersonate the user. **Pass-the-hash:** steals the **NTLM hash** from one machine and replays it to authenticate to other systems, with no need to crack the password |
| **Wireless replay** | In older protocols like **WEP**, attacker captures authentication traffic and replays it to gain access |
| **Transaction replay** | Attacker captures a transaction request and **replays it repeatedly** to abuse a financial transaction |

### Preventions

| Control | How it helps |
|---|---|
| **Timestamps** | Each authentication or transaction message carries a timestamp, and the server accepts it only **within a short time window** |
| **Nonces** | "Number used once": a random unique value generated by the server and included in the transaction or challenge. If the **same nonce appears twice, reject it** |
| **Short-lived session tokens** | Tokens expire quickly, so a stolen one is soon useless |
| **MFA** | A replayed password or hash alone is not enough |
| **Secure transport protocols** | Strong encryption in transit (e.g. TLS) stops the attacker from capturing the data in the first place |

🔑 Replay works because the captured data is **valid**. The defenses make a captured message **expire** (timestamps, short-lived tokens) or become **single-use** (nonces).

> **Exam tip:** "Same transaction processed multiple times" or "captured token reused" points to a replay attack. "Number used once" points to a nonce. "NTLM hash used without cracking" points to pass-the-hash.

## 6. Privilege Escalation

An attacker gains **permissions or rights they are not supposed to have**.

| Type | How it works |
|---|---|
| **Vertical** | Attacker with **limited privileges** gains **higher** ones, e.g. from a low-privileged account to **root/admin** |
| **Horizontal** | Attacker gains access to **other accounts' resources at the same privilege level** |

### Common causes

| Cause | How it is used |
|---|---|
| **Unpatched OS vulnerabilities** | Exploiting known OS flaws to gain higher privileges |
| **Misconfigurations** | Exploiting weak or wrong settings to gain privileged access |
| **Application flaws** | Using flaws such as SQL injection to reach higher-level access |
| **Credential exploitation** | Using credentials the attacker has harvested |

### Preventions

| Control | How it helps |
|---|---|
| **Least privilege** | Accounts hold only the rights they need, limiting the damage of a compromise |
| **Rapid patching** | Closes known OS and application flaws |
| **Configuration hardening** | Removes weak or default settings |
| **Proper authentication checks** | MFA and strong verification before sensitive access |
| **Monitoring** | Detects unusual privilege changes and access |

🔑 Vertical = **up** (low to high privilege). Horizontal = **sideways** (same level, different account).

> **Exam tip:** "Standard user becomes admin" points to vertical escalation. "User reads another user's data at the same level" points to horizontal escalation. **Least privilege** is the best preventive control.

## 7. Forgery

The attacker **tricks a system into believing** that a legitimate user or server is making the request.

| Type | How it works |
|---|---|
| **CSRF / XSRF** (Cross-Site Request Forgery) | Attacker tricks an **authenticated user's browser** into sending a request to a site where the user is **already logged in**. Also called a **one-click attack**. The attacker **cannot read the response**; the goal is to make a state-changing request (transfer, password change) |
| **SSRF** (Server-Side Request Forgery) | Attacker tricks the **server** into making a request **on the attacker's behalf**, so the request looks legitimate because it comes from the trusted server, often to reach internal systems |

### CSRF preventions

| Control | How it helps |
|---|---|
| **Anti-CSRF token** | A unique token must accompany each request, and a forged request from another site does not have it |
| **SameSite=Lax cookies** | The browser does **not attach the cookie** when the request comes from another website |

🔑 CSRF abuses the server's trust in the **user's browser**. SSRF abuses other systems' trust in the **server**.

> **Exam tip:** "User clicked a link while logged in and an action happened" points to CSRF. "Server fetches a URL or internal resource the attacker supplied" points to SSRF.

## 8. Directory Traversal

An attacker **manipulates a file path** supplied to a web application to access files **outside the directory the application was meant to access**.

- Using traversal sequences such as `../`, the attacker can climb up to the **file system root** and reach critical, sensitive files.
- Attackers use **encoding tricks** to bypass weak filters.
- It is not only data theft: traversal can also be used to **add or overwrite files**.

### Preventions

| Control | How it helps |
|---|---|
| **Input validation** | Reject any user input that contains traversal sequences |
| **Canonicalization** | Resolve the input to its **canonical absolute path** first. Anything that lands outside the intended folder is discarded |
| **Least privilege** | The application account can reach only the files it needs |
| **Chroot jail** | Runs the web application inside a **chroot container**, so sensitive system files simply do not exist in the file system it can see |
| **WAF** | Detects and blocks traversal requests |

🔑 Canonicalization defeats **encoding tricks**, because the path is resolved to its real form **before** the check is made.

> **Exam tip:** `../` in a URL or file parameter points to directory traversal. The best code-level fix is **canonicalization with input validation**.

## 9. Password Attacks

| Mode | Description |
|---|---|
| **Online** | Attacker sends login attempts to a **live system** |
| **Offline** | Attacker **already has the password hashes** and cracks them on their own machine |

| Attack | How it works |
|---|---|
| **Brute force** | Tries **every possible password** against a single account until one works |
| **Dictionary** | A smarter brute force that uses a **wordlist of likely passwords** |
| **Hybrid** | Dictionary words plus **rules that mutate them predictably** (e.g. `Summer` → `Summer2024!`) |
| **Rainbow table** | **Precomputed lookup tables** that map password hashes back to plaintext |
| **Password spraying** | Instead of many passwords on one account, tries **1 or 2 common passwords across thousands of accounts**, which avoids lockout |
| **Credential stuffing** | Takes username/password pairs **from previous breaches** and tries them on other sites, hoping the user **reused** the password |

### Preventions

| Control | How it helps |
|---|---|
| **Strong password policy** | Longer, harder-to-guess passwords |
| **Account lockout** | Locks the account after a few failed attempts |
| **Rate limiting** | Slows the number of attempts allowed |
| **MFA** | A guessed or stolen password alone is not enough |
| **Salted password hashing** | A unique salt per password defeats rainbow tables |
| **Monitoring** | Detects unusual login patterns |

🔑 Spraying = **many accounts, few passwords**. Brute force = **one account, many passwords**. Stuffing = **leaked credentials, reused passwords**.

> **Exam tip:** "Same password tried against many accounts" points to spraying. "Credentials from another breach" points to credential stuffing. **Salting** beats rainbow tables, and **key stretching** slows brute force.

## 10. User Enumeration

A technique attackers use to **discover which usernames are valid** on a target system, so they can then focus password attacks on real accounts.

| Method | How it works |
|---|---|
| **Error messages** | The application reveals what exists. E.g. the user enters an email and gets "**user not found**", which confirms that email is not in the system (and any other message confirms it is) |
| **Response time** | Even with one generic error message, the **time to respond** gives it away. A **short** reply means both username and password were wrong. A **slightly longer** reply means one of them was correct (the server did extra work checking the password) |
| **Subtle response differences** | The page shows the same message, but the response **differs underneath**: page length, whether a **cookie** is set, the **HTTP status code**, etc. |

🔑 The fix for all three is **identical behavior** for valid and invalid usernames: the same generic message, the same response content, and a consistent response time.

> **Exam tip:** "Login says the username does not exist" points to enumeration through error messages. "Different response times for valid vs invalid accounts" points to timing-based enumeration. The best message is a generic "invalid username **or** password".

## 11. MFA Bypass

Attackers do not break MFA itself; they go **around** it.

| Attack | How it works | Defense |
|---|---|---|
| **MFA fatigue / push bombing** | Targets **push-based MFA** (a simple Approve / Deny prompt). Attacker floods the user with prompts until they approve one | Move to **number matching** |
| **SIM swapping** | MFA codes are sent by **SMS**, so the attacker **ports the victim's number to their own SIM** and the codes go to the attacker | Avoid SMS; use an **authenticator app or hardware token** |
| **Session hijacking** | After the user completes MFA, the server issues a **session token**. An attacker who steals that token **bypasses MFA entirely** | Short-lived tokens, secure cookie flags, TLS |
| **MFA fallback abuse** | Systems offer a **fallback** for users who cannot access MFA. If the fallback is **weak**, the attacker uses it as an alternate path in | Make the fallback as strong as the primary method |

🔑 MFA is only as strong as its **weakest path**: the approval prompt, the delivery channel (SMS), the session token, or the recovery option.

> **Exam tip:** "User approved a prompt after repeated notifications" points to MFA fatigue, and the fix is **number matching**. "Phone number transferred to a new SIM" points to SIM swapping.

## 12. Skimming

An attacker places a device or code that **captures card data** as it is typed or swiped. It can be **physical or digital**.

| Type | How it works |
|---|---|
| **Card reader skimmer** | A **hardware device** the attacker physically attaches to a legitimate card reader |
| **ATM skimmer** | Criminal installs a skimmer **over the card slot**, a **camera near the keypad**, and sometimes a **fake keypad** on top of the real one, to record card details and PIN |
| **Point of sale (POS)** | **Hardware or software** skimmer. It reads card data from **system memory** while it is being processed, **before it is encrypted** |
| **E-commerce skimmer** | **Digital** skimming, also called **Magecart** attacks: malicious code on the online checkout page captures card details as customers type them |

### Defenses

| Control | How it helps |
|---|---|
| **EMV chip** | A small chip performs a **cryptographic action** and generates a **cryptogram** that **cannot be reused** for another transaction, so captured data is worthless |
| **Tokenization** | Replaces sensitive card data with a **random substitute value** |

🔑 Skimming steals data **at the point of capture**. EMV makes captured data **unusable**, and tokenization means there is **no real card data** to steal.

> **Exam tip:** "Device attached to a card reader or ATM" points to physical skimming. "Card data stolen from memory before encryption" points to POS malware. "Malicious script on a checkout page" points to Magecart.