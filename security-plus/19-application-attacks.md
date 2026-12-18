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

## 4. Buffer overflow
- A buffer overflow attack happens when a program writes more data to a memory buffer than the buffer was desgined to hold is called as buffer overflow 


1. What is a stack
- A region of memoryt used to store local variables and function return address
- The goal is to overwrite thr return address to point to attacker controlled code  and this is called smashing the stack 

2. What is heap
- Region of memory used for dynamic allocations like things you ask at runtime 
- When the attacker overflows a buffer that was allocated on the heap and overwrites the adjacent buffer too and redirect the code to their choosing (attackers code)

shellcode: The pointed code will next open the shell command as that was the goal from beginnin g 

- Preventions
1.  Safe code practises - Perforn bounds checking automatically in modern language 
2. Stack canary: A known random value that the sysem is gonna place in between known addresses and retrurn functuons 
3. Data exectuion prevention - Marks regions of memory as non executable 
4. 