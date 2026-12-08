# Domain 1 - Fundamentals Of Security

## Information Security
- The practice of protecting data and information itself from unauthorized access, modificatio, disclosure or destruction

## Information system security
- The practice of protecting the **systems that stores, process and transmits data** 
- Example: Servers, disks, laptops etc.

## 1.  Threats and Vulnerabilities 
- **We exist to prevent threats exploiting vulnerabilities in our systems**

### 1.1 WHAT IS A THREAT?
- Anything or anyone that has the **potential to cause harm** to the system
- A possibility, not guarantee
- Threat can be **intentional or unintentional**

### 1.2 WHAT IS A VULNERABILITY
- **A weakness in a system, a process, or a person that a threat can exploit**
- Example: User having password 1234 
- Vulnerabilities are in our control and can be fixed before the bad actos can find it 

### 1.3 WHAT IS A RISK
- Calculated likelihood of a **threat being successful in exploiting a vulnerability and the impact of it** 

> ## NOTES
1. Having a threat but no matching vulnerability is a low risk 
2. Having a vulnerabibility and no threat targetting it is also a low risk  

### 1.4 FOUR OPTIONS TO DEAL WITH RISK 
1. Mitigate it: Adding control to reduce the chances
2. Transfer it: Buying cyber insurance
3. Avoid it: Stop being in a risk place
4. Accept it: Accept the risk if the impact is more than the fix needed to be done 

## 2. CIA TRIAD
- CIA stands for Confidentiality, Intergrity and Availability 

### 2.1 CONFIDENTIALITY
- **Protection of information from unauthorized access or disclousre**

### 2.2 WHY IT MATTERS?
1. Personal Privacy
2. Business advantage
3. Regulatory Compliance 

### 2.3 HOW DO WE MAINTAIN CONFIDENTIALITY
1. **Encryption** - Scrambles readable plaintext into unreadable ciphertext using mathematical algorithms and key 
2. **Access Controls** - Usernames and passwords and says who can see what
3. **Data Masking** - Replacing sensitive data with characters that have the same format but reveal nothing
4. **Physical security** - Locks on server rooms doors etc. Providing physical security to data/information 
5. **Training and awareness** - Phising simulation and training for employees

### 2.4 INTEGRITY 
- The data has not been altered with, tampered or destroyed with anyone who do not have the access of doing it

### 2.5 WHY IT MATTERS
1. **Data Accuracy** - Wheter the data is unchanged fromm its original form 
2. **Trust** - Making the system credible 
3. **System Operability** - Tampered data can lead to catastrophic actions from automated systems 

### 2.6 HOW DO WE MAINTAIN INTEGRITY
1. **Hashing** - A fixed length value that is calculated using a mathematical function 
2. **Digital Encryption** - Provides confidentiality and prood of origin 
3. **Check Sum** - Similar to hash, but uses a simpler algorithm and provides a smaller value
4. **Access Controls** - Role base access to touch sensitive data 
5. **Audits** - Review system logs, config changes to determine bad practise

> **Exam Tip** : Integrity in exam means hashing 

### 2.7 AVAILABILITY
- **Data, Devices, networkls and resources are up and running when authorized users need them**

### 2.8 WHY IT MATTERS
1. Ensure business continuity 
2. Customer trust 
3. Protect org's reputation 

### 2.9 HOW DO WE MAINTAIN AVAILABILITY
1. Server Redudancy - Use Load balancers so servers can take over
2. Data Redudancy - Storing copies of data 
3. Network Redudancy - Multiple paths for data to travel 
4. Power Redudancu - Backup power to run servers etc. 
5. Fault Tolerance - Systems ability to operate if one or more systems fail 
6. Resilience - System to recover quickly 

> Exam Tip: Keyword is Reduduancy to see in exam 

### 2.10 Non-Repudiation
- **Having undeniable, verifiable proof that a specific person or system has performed a specific action**
- We use digital signature 

### 2.11 DIGITAL SIGNATURE
Created by hashing a message and encrypting the hash with senders private key 

### 2.11 WHY IT MATTERS
1. Authenticity 
2. Intergrity
3. Accountability

### 2.12 HOW DO WE MAINTAIN AVAILABILITY
1. Digital signature 
2. Audit Trail

### 2.11 Authentication 
- Process of verifying if a system or a user of who he claims to be 

### 2.12 FIVE AUTHENTICATION FACTORS
1. something you know - Knowledge factor 
2. Something you have - Possession factor l
ike Authenticator app 
3. something you are - biometric factor
4. something you do -  
5. somewhere you are - Location factor
- **ABOVE ARE SFA - SINGLE FACTOR AUTHENTICATION**

### 2.13 AUTHORIZATION
- Process of what an authenticated user can do 

### 2.11 WHY IT MATTERS
1. Protect sensitive data 
2. Intergrity 

### 2.14 TYPES OF AUTHORIZATION 
1. RBAC - ROLE BASED ACCESS CONTROL - ROLE
2. RULE BASED ACCESS CONTROLS - Certain IP etc
3. ATTRIBUTE BASED ACCESS CONTROL
4. DISCRETIONARY ACCESS CONTROL - Where owner of a resource can choose who else can access it 
5. MANDATORY ACCESS CONTROL - Users should have matching or more to access a certain data 

### 2.15 ACCOUNTING
- The process of monitoring, logging and tracking user and system activity so that a verifiable record exists of what happened, who did it and when 

### 2.16 HOW DO WE DO IT
1. Audit Trials 
2. Regulatory Compliance 
3. Forensic Analysis 
4. Resource optimization 

### 2.17 DEFENSE IN DEPTH 
- **A security stratgery that uses multiple layers of overlapping controls so other remnain if one fails**

### 2.18 LAYERS OF SECURITY 
1. **PERIMETER LAYER**
- Includes firewalls, web application firewalls, DDoS protection from Cloudflare or AWS 
- **FILTER OUT BAD TRAFFIC**

2. **NETWORK LAYER**
- Do microsegmentation; Basically segment the networks into smaller zones using VLANs

3. **ENDPOINT LAYER**
- This is where things like antivirus, endpoint detection and response, allow whitelisting etc can be done 

4. **APPLICATION LAYER**
- Code reviews, patching applications etc. 

5. **DATA LAYER**
- DLP - Data Loss Prevention 
- Encryption at rest can be done 

6. **IAM - Identity and Access management**
- Related to MFA, SSo etc 

7. **HUMAN LAYER**
- Security awareness
- Phising simulations etc 

### 2.19 LEAST PRIVILIGE
- Security principle that says anyone and everything should be given with the least permissions provided to do the necessary access

### 2.20 WHY IT MATTERS
1. Limit Blast Radius 
2. Insider threat management 
3. Shrinking attacking surface
4. Regulatory compliance 

### 2.21 HOW WE CAN ACHIEVE
1. RBAC
2. JIT acess - Just In Time access - Provide elevated access for a certain amount of time 
3. Seperation of duties
4. Regular access review 

### 2.22 ZERO TRUST 
- A security model that assumes no users, no accounts must be trusted by default 

### 2.23 KEY PRINCIPLES
1. **Adaptive Identity** 
2. **Threat scope reduction** - Microsegmentation, how far attacker can move once he is in 
3. **Policy Driven Access Control** - allow the user to access if he is from a certain counrtty etc 
4. **Secure Zones** - Contains most sensitive data, and needs to be isolated from the rest of the data 
