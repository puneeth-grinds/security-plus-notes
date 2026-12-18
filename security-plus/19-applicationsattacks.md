# Doamin 2 - Application Attacks 
- An application attack is an attack that targets the input handling, or the credential mechansism ogf an application rahterrt than the underlying network or OS layer 

## 1. SQL Injection 
- an attack technique where a user exploits a website because of its poor input handling through malicious input queries that the database then executes is called 
- SQL is structured query language and it is a query language tot alk to db 

1. Error-based SQL Injection 
- Broken SQL statements so the database can return a verbose error message 

2. Blind SQL Injection 
- The attacker has to ask db true or false questions and has to understand how the application behaves 

- Preventions
1. Parameterized queries
- Developer writes the SQL query with the placeholders and then passes the users query seperately 

2. Input validation or sanitization 
- reject or escape characters that shpildnt appear in username 

3. WAF - Web application firewall - to track SQL injection patterns and reject them 
