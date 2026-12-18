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

## 4. Cross-Site Scripting
- Also referenced as XSS when an attacker injects malicious scripts, usually js into a trusted web page

1. Reflected XSS
- A malicious script is usally included in a request, often as a part of URL parameter 
- Website immediately reflects that input without sanitizing the request 
- One way trip and not stored in server

2. Stored XSS
- Also known as persistent cross-site scripting 
- Attacker submits the malicious script into a field that the website stores the database 

3. DOM based XSS
- The presentation of the page that the browser builds when it loads the html 
- This attack happens on the client side where the page reads the data from the URL, or a local storage amnd writes it into the page wothout sanitizing it 

- Latyer they can steal cookies or write up a fake login. page to steal the credentials from the user 

- There are ways i which we can prevent th is 
1. Output Encoding 
- When the user provided data is written into the page the dangerous characters should be encoded 

2. Input validation 
- Applications should reject dangerous characters from the user input 

3. Content Security Policy - CSP Header
- A header that sends the browsere and says execite the scripts from therse specific sources only 

4. HTTPOnly and secure flags
- It will ensure that JavaScript will not be allowed to read the cookie 
