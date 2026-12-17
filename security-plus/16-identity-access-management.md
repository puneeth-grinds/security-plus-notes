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

---

## 4. Authentication and MFA

**Authentication** verifies that the identity of a user belongs to that system or device.

### Five Authentication Factors

| Factor | Type | Example |
|--------|------|---------|
| Something you **know** | Knowledge | Password, PIN |
| Something you **have** | Possession | Authenticator app, smart card |
| Something you **are** | Biometric | Fingerprint, face scan |
| Something you **do** | Behavioral | Typing pattern, gait |
| Somewhere you **are** | Location | GPS, IP geolocation |

Using any **one** factor alone is **SFA (Single-Factor Authentication)**. **MFA** combines **two or more different factors**.

### MFA Methods

| Method | What it is |
|--------|-----------|
| **Hard Token** | **Physical device** used to authenticate (e.g., **YubiKey**) |
| **Soft Token** | **Software** doing the same job as a hard token, but running on a **user-owned device** |
| **Biometrics** | **Something you are**; based on a physical characteristic |
| **OTP** (One-Time Password) | Code valid for **a single login or a short window** |
| **Backup Code** | List of **one-time-use codes**, stored by the user **in case they lose their MFA** |

> 🔑 **MFA = different factor types.** A password plus a PIN is still SFA, since both are "something you know".

> 🔑 **Hard token = physical device. Soft token = app on your own device.**

---

## 5. Federation and Single Sign-On (SSO)

| Term | What it is |
|------|-----------|
| **Federation** | Establishing **trust between two or more separate identity domains**, so users in one domain can access an account in another **without having an account there** |
| **SSO** | The **user-facing experience**: log in **once**, then access **many applications** |

### Protocols

| Protocol | What it does |
|----------|-------------|
| **SAML** (Security Assertion Markup Language) | Used in **enterprises for SSO**. The **service provider redirects to the identity provider**, which returns a **signed SAML assertion** for the user, who can then access the service |
| **LDAP** (Lightweight Directory Access Protocol) | Used to **query and manage directory services** like **Microsoft Active Directory** |
| **OAuth** (Open Authorization) | Grants applications **limited access to a user's resources without sharing the user's password** |

> 🔑 **Federation = trust between domains. SSO = log in once.** Federation is the mechanism that often makes SSO possible across organizations.

> 🔑 **OAuth = authorization (what an app may access), not authentication.** SAML handles the "who are you" side for enterprise SSO.

---

## 6. Access Control Models

A framework that defines **how access decisions are made**.

| Model | How it works |
|-------|-------------|
| **RBAC** (Role-Based) | Access based on **job role** (admin, analyst, viewer) |
| **Rule-Based** | Access based on **rules** (certain IP, time of day) |
| **ABAC** (Attribute-Based) | Access based on **attributes** (department + clearance + location) |
| **DAC** (Discretionary) | The resource **owner** decides who else can access |
| **MAC** (Mandatory) | Access based on **classification labels**; user clearance must **match or exceed** the data label |

**Time-Based Access Controls:** access and permissions work **only within a certain time window**.

> 🔑 **RBAC = role. Rule-based = rules. ABAC = attributes. DAC = owner decides. MAC = labels.**

> 🔑 **MAC is the strictest**: users cannot change access, since the system enforces labels. DAC is the most flexible, since owners decide.

---

## 7. Access Management and Review

The **ongoing operational discipline** of making sure the **right people have the right amount of access**, following principles like **least privilege** to avoid **privilege creep**.

| Component | What it is |
|-----------|-----------|
| **Authentication** | **Prove user identity** before access, so the **right authentication mechanism** must be in place |
| **Policies** | **Logical and technical policies** that enforce good security discipline. **Admin and business policies** are **readable rules** on how access and permissions should be granted within the org |
| **Access Review** | **Periodic process** confirming every user's access is **still appropriate for their role and work** |

Access reviews help catch:

- **Privilege creep**
- **Orphaned accounts**
- **Policy violations**

> 🔑 **Access review is the control that catches privilege creep and orphaned accounts.** Both slip in silently, so they need periodic checks.

---

## 8. Modern Password Concepts

| Concept | What it is |
|---------|-----------|
| **Passkey** | A **cryptographic credential that replaces the password**; the **private key stays on the user's device** and the **public key is stored on the server** |
| **Password Manager** | **Generates and stores strong passwords** for the user |
| **Passwordless Authentication** | A **broader category** of authentication that involves **no user-typed password at all** |

> 🔑 **Passkey = public/private key pair.** The server never holds a secret an attacker could steal in a breach, only the public key.

> 🔑 **Passkeys are one form of passwordless authentication.** Passwordless is the category; passkeys are a specific method within it.

---

## 9. Password Best Practices

| Practice | What it means |
|----------|--------------|
| **Length** | **More characters make a password harder to crack**. NIST recommends a **minimum of 8 characters** for user-chosen passwords |
| **Complexity** | A **mix of characters**, including lowercase and uppercase |
| **Reuse** | Using the **same password across multiple sites** is **very risky** |
| **Expiration** | **Changing the password after a fixed period** |
| **Age** | Setting a **minimum or maximum age** (see below) |
| **Compromised Credential Monitoring** | **Checking whether a password has been compromised** (e.g., appeared in a breach) |

### Password Age

| Setting | What it means |
|---------|--------------|
| **Minimum Age** | The **shortest time** a password must be kept before it **can be changed** |
| **Maximum Age** | The **maximum number of days** before the password **must be changed** |

> 🔑 **Length beats complexity.** Each extra character multiplies the work needed to crack a password.

> 🔑 **Minimum age stops users from cycling back to an old password** by changing it several times in a row. Maximum age forces periodic changes.

> 🔑 **Reuse is the big risk.** One breached site exposes every other account that shares the password (credential stuffing).

> 🔑 **Modern NIST guidance favors length and breach checking over forced rotation.** Change passwords when there is evidence of compromise, not just on a calendar.