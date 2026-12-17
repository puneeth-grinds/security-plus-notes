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

## 2. Provisioning and Deprovisioning 
- Provision - creation of user accounts, assigning permissions and granting access to systems 
- Deprovisioning - Removal/deletion of user accounts, removing permissions and revoking 

- Account lifecycle 
1. Provisioning
- creation of user accounts, Group assignment

2. Permission Assignment 
- Direct assignement - Grant permission for a singel suer
- Group/Role based assignement - Grant a permission to a group and then add the user to that group 

3. Lifecycle changes
- When an employee changes roles insde the compan like moving from sales to eng theitr permission also changed and hence we need to add new roles and removce the older one else will lead to priviligef creep

4. Deprovisioning 
- Removal/deletion of user accounts, removing permissions and revoking in a timely mannered 