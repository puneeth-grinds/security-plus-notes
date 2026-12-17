# DOMAIN 4 — Identity and Access Management

> Helps identify **who someone is** and **what they are allowed to do**.

---

## 1. Identity Proofing

The process of **verifying that a user is who they claim to be before issuing an account**.

| Concept | What it answers |
|---------|----------------|
| **Identity Proofing** | Is this person **who they claim to be**? (done **before** the account exists) |
| **Authentication** | Is this the **same person who registered** this account? (done **every time** they log in) |

### Proofing Methods

| Method | How it works |
|--------|-------------|
| **Document Verification** | Verifies **government-issued IDs** |
| **Biometric Verification** | Compares a **measurable physical sample** against an **enrolled sample** |
| **Knowledge-Based Authentication (KBA)** | Asks a question that, in theory, **only the user should know** |

### KBA Types

| Type | How it works |
|------|-------------|
| **Static KBA** | **User chooses** the question (e.g., first pet, street they grew up on) |
| **Dynamic KBA** | System **pulls questions from credit bureau records** or other data sources |

> 🔑 **Proofing = who are you really (once, at enrollment). Authentication = are you the same person (every login).**

> 🔑 **Dynamic KBA is stronger than static.** Static answers (pet names, streets) can often be found on social media; dynamic questions come from records the attacker is less likely to know.

---

## 2. Provisioning and Deprovisioning

| Term | What it is |
|------|-----------|
| **Provisioning** | **Creating** user accounts, **assigning permissions**, and **granting access** to systems |
| **Deprovisioning** | **Removing/deleting** accounts, **removing permissions**, and **revoking access** |

### Account Lifecycle

| Stage | What happens |
|-------|-------------|
| **1. Provisioning** | Account is **created** and the user is assigned to **groups** |
| **2. Permission Assignment** | Permissions are granted (see below) |
| **3. Lifecycle Changes** | Employee **changes roles** (e.g., sales to engineering): **add the new role's permissions and remove the old ones** |
| **4. Deprovisioning** | Account removed and access revoked **in a timely manner** |

### Permission Assignment Methods

| Method | How it works |
|--------|-------------|
| **Direct Assignment** | Grant a permission to a **single user** |
| **Group / Role-Based Assignment** | Grant the permission to a **group**, then **add users to that group** |

> 🔑 **Lifecycle changes without removing old access = privilege creep.** The old role's permissions pile up on top of the new ones.

> 🔑 **Group/role-based assignment scales better than direct.** Change the group once and every member is updated; direct assignment means editing each user.

> 🔑 **Deprovisioning must be timely.** A leftover account from a departed employee is an open door (an orphaned account).

> 🔑 **Orphaned account** = an account that still exists but is **not attached to any entity or user**.

---

## 3. Account Types

Different accounts serve different purposes and need their **own security controls**.

| Account Type | What it is |
|--------------|-----------|
| **User Account** | Standard account assigned to an **individual employee or contractor** for **day-to-day work** |
| **Privileged Account** | **Elevated permissions**; can have **admin rights** to perform actions on other accounts |
| **Service Account** | **Non-human** account used by **apps, scripts, and systems** |
| **Third-Party Account** | For users who are **not direct employees**, such as **contractors and vendors** |
| **Emergency Access Account** | **Highly privileged** account used **only when the normal authentication path is unavailable** |

### Privileged Account Scopes

| Scope | Admin access over |
|-------|------------------|
| **Global** | The **entire tenant** |
| **Local** | A **single system** |

> 🔑 **Privileged accounts are the top target.** Compromising one gives an attacker control over other accounts, so they need the strongest protections.

> 🔑 **Emergency (break-glass) accounts are a last resort.** Use only when normal authentication fails, and monitor and alert on every use.

> 🔑 **Service accounts have no human owner logging in.** Restrict them to least privilege and avoid interactive logins.

## 4. Authentication and MFA
- Authentication is the process of verifiying identity of a user belongs that system or device 

Five authentication factors:

| Factor | Type | Example |
|--------|------|---------|
| Something you **know** | Knowledge | Password, PIN |
| Something you **have** | Possession | Authenticator app, smart card |
| Something you **are** | Biometric | Fingerprint, face scan |
| Something you **do** | Behavioral | Typing pattern, gait |
| Somewhere you **are** | Location | GPS, IP geolocation |. 

- all of the above are SFA - Single factor authetication 
- We need MFA
- MFA methods to know 
1. Hard token
- Physical device used to authenticate
- Example: YubiKey

2. Soft token 
- Software performs the sae job that is donw vi hard tokem but runs on user owned device

3. Biometrics
- Siomething you are and it is physical 

4. OTP - One time password
- Code valud for single login or a short window 

5. Backup code
- List of one time use codes and stored by uised just in case thr user looses the MFA

## 5. Federation and Single sign on 
- Federation is establishing a trust between two or more seperate identity domains 
- Users in one domain can access an account in another domain withgout actualluy having an account there 

- Single sign on
- User facing experience where users can login once and can then access many different applications 

1. SAML - Security assertiions markup language
- Used in enterprises for single sign on 
- Service provider redirects to Identity provider and then freom there we get a SAML sigbed certificate for the user and n ow the user can access the service 

2. LDAP
- Lighweright Directory Access Protocol
- Used to query and manage directory services like microsoft active directort etc.

3. OAuth - open Authorization 
- Grant applications limited access to users resources without sharing the users pwd

## 6. Access Control Models 
- Framework that defines ow access decisions are made

 Type | How it works |
|------|-------------|
| **RBAC** (Role-Based) | Access based on job role (admin, analyst, viewer) |
| **Rule-Based** | Access based on rules (certain IP, time of day) |
| **ABAC** (Attribute-Based) | Access based on attributes (department + clearance + location) |
| **DAC** (Discretionary) | Resource **owner** decides who else can access |
| **MAC** (Mandatory) | Access based on **classification labels** — user clearance must match or exceed data label |
- Time based access contreols - Access and permissiosn works only when they are in a certain time window

## 7. ACcess Mnagement and review
- On going operational disciple of making sure that right poeple have the right amoiut of access adn follow principoles like least privilige t avoind privilifge creep etc is called acces management and review 

1. Authentication
- Prove users identty when they want to access a system so we need to ensure we have th right authentcation mechanism in place accordingly 

2. Policies
- Logical and technical policies to ensure that we follow certain disciplines to provide the besty security 
- Admin and business policies are readbale poloicies hoiw access and permissions should be granted woithin in an org 

3. ACcess review
- Periodic procerss that every user access is still appropriate for their role and work 
- They are helped to catvch privilge creep, orphaned accounts and Policy violations 

## 8. Modern password Concepts

1. passkey
 - Cryptoraphuc credentiual that replces that password
 - Private key will be on the users device and pblic key woll be on the server 

2. Password managers
- Generates and stores strong password that the uyser touches 

3. Passwordless authentication
- a broader categorty of auythentication wjere it dfoes not not incvolve user typed password at all 

## 9. Password best practices
1. Length - Additional character increases the hardness for it to be cracked
- NIST recommends 8 characters for user choosen pwd

2. Complexity
- mix of characters, and lower and upper case etc.

3. Reuse
- Using same pwd across multiple site and it is very risky 

4. Expiration
- change pwd after a fixed period 

5. Age - setting minimum or maximum age
- minimum age -  shortest time period before which it should be changed, maximum age - max number of days before pawd must be cahnged 

6. compromiosed credental monitoring 
- Practise on checkinf if the pwd has been compromised
