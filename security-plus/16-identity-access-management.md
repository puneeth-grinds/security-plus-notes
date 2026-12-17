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

- Orphaned accounts - Accounts exits and is not attached to an entity/user

## 3. Account Types
- differnt accounts are set for different purposed and have their own security 

1. User account 
- Standard account assigned to an indiviual employee or contractor for theitr ay to day work 

2. Priviliged accounts
- Elveated permissions and can have admin rights to perform actions on anothetr accounts 
- Global account can have admin access for entire tenant 
- Local account has admin access for a single system 

3. Service Accounts
- Non human accounrts used by apps, scripts and systems 

4. Third party accounts
- Accounts created for users who are no direct employe to the org and are contractors and vendors 

5. emergency access accounts
- Highly priviliged accoutns used oly when normal autheticatipo path is not avaiabe 
