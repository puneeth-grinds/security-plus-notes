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

## 2. Commmand and code injection attacks 
- Like the SQL Injection the applications takes the user input and without any sanitization the commands are executed in the underlying infrastructure 

1. Operating system Comnmadn injection 
- Occurs when an attacker is capable of executing his choice of commands in the underlying OS

2. LDAP Injection 
- Protocol used to manage directory services like Active directory 
- Attacker can execute boolean codes to get the username and pwds and we need to prevent them through validation and sanitizatrion 

3. XML Injections
- XML is used by many web applications to extarct data 
- If application takes input from user and parses it, an attacker can use it for his advantage

1. XXE Attack - XML External Entity
- When an attacker submits an external file referneces to a local file or an internal resource file 

2. XML Bomb
- An XML file that has nested entities which will parse exponentially when parsed
