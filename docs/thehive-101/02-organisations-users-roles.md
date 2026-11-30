# TheHive Organisations, Users & Roles

> **TheHive 101 · Episode 02** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Why the admin organisation can't work cases, how profiles control what each user can do, and how to set up the lab's organisation, analyst and Shuffle account.

▶ **Watch:** [youtu.be/M0yQtQj4jRc](https://youtu.be/M0yQtQj4jRc) · **Series:** [TheHive 101](README.md) · **Lab files:** guide [05](../05-shuffle-thehive.md) (section 5.1)

> Learning lab. Synthetic data. Least privilege for every account.

```mermaid
flowchart TB
    subgraph ADM["🏛️ admin organisation"]
        A1["admin@thehive.local<br/>profile: admin"]
    end
    subgraph LAB["🔐 SOC-Lab organisation"]
        direction LR
        U1["analyst<br/>profile: analyst"] ~~~ U2["shuffle service account<br/>profile: analyst + API key"]
    end
    ADM -->|"creates orgs, users,<br/>licence, settings"| LAB
```
*The platform admin builds the house. Analysts live in it.*

---

## Start with a question

You log in as `admin@thehive.local` and try to create a case. There's no option for it. Why?

- **A.** The licence is missing
- **B.** The default **admin** organisation is for platform administration; cases live in other organisations
- **C.** The admin user is read-only
- **D.** You need to restart TheHive

Hold your answer.

---

## 1. Organisations

An **organisation** is a separate space with its own cases, alerts, users and settings. TheHive starts with one called **admin**, which is only for administering the platform: creating organisations, profiles, licences and global settings. **It cannot manage cases.**

This lab uses one working organisation, `SOC-Lab`. (The Community licence allows one.)

---

## 2. The everyday analogy: an apartment building

The **building manager** (admin organisation) hands out keys and fixes the lifts but doesn't live in any apartment. Each **apartment** (organisation) has its own residents (**users**), and each resident's key opens certain doors (**profile**).

---

## 3. Profiles: what a user can do

A user has **one profile per organisation** they belong to.

| Profile | Can | Lab use |
|---|---|---|
| **admin** | Administer the whole platform (in the admin org) | `admin@thehive.local` only |
| **org-admin** | Manage users and settings of one organisation, and work cases | Optional |
| **analyst** | Create and edit cases, tasks, observables | You, and the Shuffle account |
| **read-only** | View only | A manager or auditor |

The predefined profiles can't all be edited; administrators can create custom profiles with exactly the permissions needed.

---

## 4. Set up the lab

```mermaid
flowchart TB
    S1["1. Log in as admin<br/>change the default password"] --> S2["2. Create organisation SOC-Lab"]
    S2 --> S3["3. Add your analyst user<br/>profile: analyst"]
    S3 --> S4["4. Add a user for Shuffle<br/>profile: analyst"]
    S4 --> S5["5. Create an API key<br/>for the Shuffle user"]
    S5 --> S6["6. Store the key in Shuffle<br/>as thehive_api_key"]
```
*Guide 05, section 5.1, step by step.*

Why a separate account for Shuffle?

- **Audit trail:** every case and observable Shuffle creates shows *Shuffle* as the author, not you.
- **Revoke one thing:** if the key leaks, you revoke the Shuffle key without touching your own login.
- **Least privilege:** it never needs admin rights.

> TheHive also supports **service** accounts for integrations. Check your licence terms for which account types count toward the Community licence's two users.

---

## 5. The answer, and three facts to remember

**Answer B.** The admin organisation is the building manager's office, not an apartment.

```mermaid
flowchart LR
    F1["1️⃣ admin org<br/>can't work cases"] --- F2["2️⃣ One profile<br/>per organisation"] --- F3["3️⃣ Separate account<br/>+ API key for Shuffle"]
```
*Three facts to remember from Episode 02.*

---

## 6. Quick practice (answers below)

**Q1.** Which profile should the Shuffle account have?

A. admin · B. org-admin · C. analyst · D. read-only

**Q2.** Can the same person be analyst in one organisation and read-only in another?

**Q3.** Give one reason not to let Shuffle use your own analyst API key.

<details>
<summary><b>Show answers</b></summary>

- **Q1: C.** It creates cases and observables, and tags cases. Nothing more.
- **Q2:** Yes. Profiles are set per organisation.
- **Q3:** Any of: you can't tell your actions from Shuffle's; revoking it locks you out too; it has more rights than needed.

</details>

---

## Try it yourself (10 minutes)

1. Create `SOC-Lab`, your analyst and the Shuffle user.
2. Create the API key and test it with request 1 in [`thehive.http`](../../soar/api/thehive.http).
3. Open the new case and check that its author is the Shuffle account.

---

## What's next

**Episode 03: Alerts vs Cases.** What's the difference, and why this lab creates cases. ▶ [youtu.be/y5EJ-JRB7Hc](https://youtu.be/y5EJ-JRB7Hc) · [Read the guide](03-alerts-vs-cases.md)

**Sources:** [About profiles](https://docs.strangebee.com/thehive/administration/profiles/about-profiles/) · [About user accounts](https://docs.strangebee.com/thehive/user-guides/organization/configure-organization/manage-user-accounts/about-user-accounts/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
