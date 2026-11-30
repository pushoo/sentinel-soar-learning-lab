# Investigate an Incident Step by Step

> **Sentinel 101 · Episode 06** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Open the brute-force incident and work it like an analyst: what fired, who and what is involved, how far it goes, and what to record.

▶ **Watch:** [youtu.be/28lvzVzgyEM](https://youtu.be/28lvzVzgyEM) · **Series:** [Sentinel 101](README.md) · **Lab files:** [`use-cases/01-brute-force.md`](../use-cases/01-brute-force.md)

> Learning lab. Synthetic data. Any containment runs against the lab test account only.

```mermaid
flowchart LR
    O["1. Own it<br/>assign, Active"] --> U["2. Understand<br/>alert, query, details"] --> E["3. Entities<br/>who, from where"] --> S["4. Scope<br/>hunt for more"] --> D["5. Decide<br/>respond, close"]
```
*Five steps, every time.*

---

## Start with a question

The incident shows one Account and one IP. You want to know whether the same IP touched **other** accounts. What do you do?

- **A.** Close the incident
- **B.** Run a KQL query on the sign-in table filtered on that IP, without the user filter
- **C.** Change the rule's severity
- **D.** Wait for another incident

Hold your answer.

---

## 1. The everyday analogy: a doctor's appointment

Read the referral (**alert**), meet the patient (**entities**), order tests (**hunting queries**), diagnose (**classification**), treat (**respond**), and write it in the chart (**comments**).

---

## 2. What's on the incident

| Part | Shows | Lab example |
|---|---|---|
| Title, severity, status | What and how bad | "Brute force then success for lab.victim… from 185.220.101.45", Medium → High |
| Alerts | Which rule fired, when | "Brute force followed by successful sign-in (Lab)" |
| Entities | Accounts, IPs, hosts | `lab.victim`, `185.220.101.45` |
| Custom details | Extra fields from the rule | `FailedCount: 37` |
| Activity log / comments | Who did what | Playbook comment, Shuffle's "TheHive case #N opened" |
| Tags | Labels from automation | `auto-enriched`, `malicious-ip` |

---

## 3. Status and ownership

```mermaid
flowchart LR
    N["New"] -->|"analyst or Shuffle<br/>takes it"| A["Active"] -->|"classification +<br/>comment"| C["Closed"]
```
*In this lab, Shuffle sets Active when it opens the TheHive case, and closes it with the analyst's verdict.*

Classifications when closing: **True positive**, **Benign positive**, **False positive**, or **Undetermined**.

---

## 4. Scope it with KQL

```kusto
SignInDemo_CL
| where IPAddress == "185.220.101.45"
| summarize Failures = countif(ResultType == 50126), Successes = countif(ResultType == 0),
            First = min(TimeGenerated), Last = max(TimeGenerated) by UserPrincipalName
```

Expected: one account, 37 failures, 1 success. More accounts would mean a wider attack (password spraying) and more to contain.

Then check what happened **after** the success:

```kusto
SignInDemo_CL
| where UserPrincipalName startswith "lab.victim"
| where TimeGenerated > ago(1h)
| order by TimeGenerated asc
```

---

## 5. Decide and record

| Finding | Action |
|---|---|
| IP on `BadIPs`, login succeeded | **True positive**: revoke sessions, reset password (lab account only) |
| Your own test from a known IP | **Benign positive** |
| Rule logic wrong | **False positive**; fix the rule |

Write the result in a **comment**: what you checked, what you found, what you did.

---

## 6. The answer, and three facts to remember

**Run a KQL query on that IP without the user filter. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Own it first:<br/>assign + Active"] --- F2["2️⃣ Entities point<br/>to who and where"] --- F3["3️⃣ Hunt to scope,<br/>comment what you find"]
```
*Three facts to remember from Episode 06.*

---

## 7. Quick practice (answers below)

**Q1.** What are the four closing classifications?

**Q2.** Where do you see that the playbook raised the severity?

**Q3.** The scope query shows five accounts from the IP. What does that suggest?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** True positive, Benign positive, False positive, Undetermined.
- **Q2:** In the incident's **activity log** and the playbook's comment.
- **Q3:** Password spraying or a wider attack: more accounts to check and contain.

</details>

---

## Try it yourself (15 minutes)

1. Open the brute-force incident. Find the entities, the custom detail `FailedCount` and the activity log.
2. Run both scope queries above and paste the results into a comment.
3. Leave the incident for Shuffle and TheHive (Shuffle 101), or close it yourself as True positive.

---

## What's next

**Episode 07: Automation Rules vs Playbooks vs Workbooks.** Three tools that sound alike. ▶ [youtu.be/HNaWbUkwQTg](https://youtu.be/HNaWbUkwQTg) · [Read the guide](07-automation-rules-playbooks-workbooks.md)

**Sources:** [Investigate incidents](https://learn.microsoft.com/azure/sentinel/investigate-incidents) · [Close incidents](https://learn.microsoft.com/azure/sentinel/close-incidents)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
