# Closing a TheHive Case with a Verdict (True Positive)

> **TheHive 101 · Episode 06** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Choose the right closing status, write a summary someone else can trust, and watch Shuffle close the Sentinel incident to match.

▶ **Watch:** [youtu.be/B4AqULFARwc](https://youtu.be/B4AqULFARwc) · **Series:** [TheHive 101](README.md) · **Lab files:** [`thehive_closed_to_sentinel.py`](../../soar/shuffle/thehive_closed_to_sentinel.py), guide [05](../05-shuffle-thehive.md) (5.4)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart LR
    C["📁 Case: Close"] --> S{"Status"}
    S --> TP["True Positive<br/>+ impact yes / no"]
    S --> FP["False Positive"]
    S --> OT["Indeterminate / Other / Duplicate"]
    TP --> M["Shuffle → Sentinel<br/>TruePositive"]
    FP --> M2["Shuffle → Sentinel<br/>FalsePositive"]
    OT --> M3["Shuffle → Sentinel<br/>Undetermined"]
```
*Your verdict in TheHive becomes the incident's classification in Sentinel.*

---

## Start with a question

The brute-force attempt succeeded against the lab victim, you revoked its sessions, and the IP is on the bad list. Which closing status fits?

- **A.** False Positive
- **B.** True Positive, with impact
- **C.** Duplicate
- **D.** Indeterminate

Hold your answer.

---

## 1. The everyday analogy: a doctor's discharge note

A discharge note gives a **diagnosis** (status), says whether there was **lasting harm** (impact), and summarises **what was done** so the family doctor understands it without the full chart. Your closing summary does the same for the next analyst, your manager and an auditor.

---

## 2. Closing statuses

| Status | Use when |
|---|---|
| **True Positive** | Real malicious or unwanted activity. TheHive asks whether there was **impact**. |
| **False Positive** | The detection fired, but nothing bad happened |
| **Indeterminate** | Not enough evidence to decide |
| **Other** | Not a security incident (for example an approved test) |
| **Duplicate** | Already handled in another case |

Closing a case also **permanently closes any pending tasks**, so finish or cancel tasks with a reason first.

---

## 3. A summary that works

```mermaid
flowchart TB
    W["What happened<br/>37 failed sign-ins then 1 success"] --> H["How we know<br/>SignInDemo_CL, BadIPs match"]
    H --> A["What we did<br/>revoked sessions, reset password"]
    A --> R["Result + follow-up<br/>no further sign-ins; MFA recommended"]
```
*Four lines: what, evidence, action, result.*

Example:

> *Password-guessing from 185.220.101.45 (BadIPs match): 37 failed sign-ins, then 1 success for lab.victim, within about 2 minutes. Sessions revoked and password reset shortly after. No further sign-ins from the IP. Recommend MFA for the lab account. Learning lab, synthetic data.*

---

## 4. What happens next (Shuffle Workflow 2)

```mermaid
sequenceDiagram
    autonumber
    participant A as Analyst
    participant H as TheHive
    participant SH as Shuffle
    participant S as Sentinel
    A->>H: Close case, True Positive, summary
    SH->>H: Find closed cases tagged sentinel
    SH->>S: GET incident 7 (etag)
    SH->>S: PUT Closed, TruePositive, SuspiciousActivity
    SH->>S: Comment with case number + summary
    SH->>H: Add tag sentinel-closed
```
*Within about a minute, the Sentinel incident is closed with your words in it.*

| TheHive status | Sentinel classification / reason |
|---|---|
| True Positive | TruePositive / SuspiciousActivity |
| False Positive | FalsePositive / IncorrectAlertLogic |
| Anything else | Undetermined |

---

## 5. The answer, and three facts to remember

**True Positive, with impact. Answer B.** The attack was real and a login succeeded.

- **A.** It wasn't a false alarm.
- **C.** Only if another case already covers it.
- **D.** You have enough evidence to decide.

```mermaid
flowchart LR
    F1["1️⃣ Status = verdict<br/>impact for TP"] --- F2["2️⃣ Summary: what,<br/>evidence, action, result"] --- F3["3️⃣ Shuffle mirrors it<br/>to Sentinel"]
```
*Three facts to remember from Episode 06.*

---

## 6. Quick practice (answers below)

**Q1.** What happens to open tasks when you close a case?

**Q2.** An analyst closes a case as **Other**. What classification does the Sentinel incident get?

**Q3.** Why does the summary matter beyond TheHive?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** They are closed permanently. Finish or cancel them first.
- **Q2:** **Undetermined** (the script only maps True Positive and False Positive).
- **Q3:** Shuffle copies it into the Sentinel incident's classification comment, so SIEM users see the outcome too.

</details>

---

## Try it yourself (10 minutes)

1. Complete or cancel every task on the brute-force case.
2. Close it as **True Positive**, impact **yes**, with a four-line summary.
3. Within a minute, open the Sentinel incident: **Closed**, **True positive**, and your summary in the comment.

---

## What's next

**Episode 07: Timelines & Dashboards.** See the story of one case and the trends across all of them. ▶ [youtu.be/ocHoAvH_dcw](https://youtu.be/ocHoAvH_dcw) · [Read the guide](07-timelines-dashboards.md)

**Sources:** [Close a case](https://docs.strangebee.com/thehive/user-guides/analyst-corner/cases/close-a-case/) · [Sentinel incidents REST API](https://learn.microsoft.com/rest/api/securityinsights/incidents)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
