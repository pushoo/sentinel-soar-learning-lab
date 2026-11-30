# KQL for Beginners: Catch a Brute-Force Attack

> **Sentinel 101 · Episode 04** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Learn the handful of KQL operators you need, then build the lab's brute-force query one line at a time.

▶ **Watch:** [youtu.be/GHgq_vHCI54](https://youtu.be/GHgq_vHCI54) · **Series:** [Sentinel 101](README.md) · **Lab files:** [`sentinel/analytics/brute-force-then-success.kql`](../../sentinel/analytics/brute-force-then-success.kql)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    T[("SignInDemo_CL")] --> W["where<br/>keep some rows"] --> S["summarize<br/>count per group"] --> J["join<br/>match two results"] --> P["project<br/>pick columns"]
```
*KQL is a pipeline: each `|` passes the rows to the next step.*

---

## Start with a question

In `SignInDemo_CL`, a failed password has `ResultType` **50126** and a success has **0**. Which line keeps only the failures from the last hour?

- **A.** `| where ResultType == 0 and TimeGenerated > ago(1h)`
- **B.** `| where TimeGenerated > ago(1h) and ResultType == 50126`
- **C.** `| summarize ResultType == 50126`
- **D.** `| project ResultType = 50126`

Hold your answer.

---

## 1. The everyday analogy: sorting your mail

Take the pile (**table**), keep only the bills (**where**), count bills per sender (**summarize**), match them against your bank statement (**join**), and write down only the sender and amount (**project**).

---

## 2. Six operators to start with

| Operator | Does | Example |
|---|---|---|
| `where` | Filter rows | `where ResultType == 50126` |
| `summarize … by` | Group and aggregate | `summarize count() by IPAddress` |
| `join` | Combine two results on keys | `join kind=inner failures on UserPrincipalName, IPAddress` |
| `project` | Choose columns | `project TimeGenerated, IPAddress` |
| `extend` | Add a calculated column | `extend Hour = bin(TimeGenerated, 1h)` |
| `let` | Name a value or a query | `let threshold = 20;` |

Plus `ago(1h)` (one hour before now) and `take 10` (a quick look).

---

## 3. Build the detection, step by step

**Step 1: look at the data.**

```kusto
SignInDemo_CL
| take 10
```

**Step 2: count failures per user and IP.**

```kusto
SignInDemo_CL
| where TimeGenerated > ago(1h) and ResultType == 50126
| summarize FailedCount = count(), LastFail = max(TimeGenerated) by UserPrincipalName, IPAddress
```

The lab data gives one row: `lab.victim`, `185.220.101.45`, **37** failures.

**Step 3: find a success after those failures.**

```mermaid
flowchart TB
    F["failures<br/>per user + IP, count, last fail"] --> J{"join on<br/>user + IP"}
    S["successes<br/>ResultType == 0"] --> J
    J --> C["FailedCount ≥ 20<br/>and success after LastFail"]
    C --> R["1 row = 1 alert"]
```

```kusto
let lookback = 1h;
let threshold = 20;
let failures = SignInDemo_CL
    | where TimeGenerated > ago(lookback) and ResultType == 50126
    | summarize FailedCount = count(), FirstFail = min(TimeGenerated), LastFail = max(TimeGenerated)
        by UserPrincipalName, IPAddress;
SignInDemo_CL
| where TimeGenerated > ago(lookback) and ResultType == 0
| join kind=inner failures on UserPrincipalName, IPAddress
| where FailedCount >= threshold and TimeGenerated > LastFail
| project TimeGenerated, UserPrincipalName, IPAddress, Location, FailedCount, FirstFail, LastFail
```

The 20 "noise" sign-ins from other users are successes with no failures, so the `join` drops them. Only the attack survives.

---

## 4. Habits that save time

- **Filter on time first.** `where TimeGenerated > ago(…)` early makes queries faster and cheaper.
- **Name things with `let`.** The threshold is easy to tune later.
- **Check the counts.** The generator printed "37 failures + 1 success". If your query says otherwise, find out why before you build a rule.

---

## 5. The answer, and three facts to remember

**Answer B.** Filter on the time window and the failure code.

- **A** keeps successes.
- **C** and **D** misuse `summarize` and `project`.

```mermaid
flowchart LR
    F1["1️⃣ Pipe | passes rows<br/>to the next step"] --- F2["2️⃣ where, summarize,<br/>join, project"] --- F3["3️⃣ Time filter<br/>first"]
```
*Three facts to remember from Episode 04.*

---

## 6. Quick practice (answers below)

**Q1.** Write a query that counts sign-ins per `Location` in the last day.

**Q2.** Why does the detection use `kind=inner` for the join?

**Q3.** What would happen if you set `threshold = 50`?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** `SignInDemo_CL | where TimeGenerated > ago(1d) | summarize count() by Location`
- **Q2:** It keeps only user + IP pairs that appear in **both** results: a success that also had failures.
- **Q3:** No result: the attack has 37 failures, below 50.

</details>

---

## Try it yourself (10 minutes)

1. Post `signins.csv` and run Step 1 in **Logs** (or Advanced hunting in the Defender portal).
2. Run Step 2 and confirm **37**.
3. Run the full query. Then change `threshold` to 40 and watch the result disappear.

---

## What's next

**Episode 05: Build Your First Detection Rule.** Turn this query into incidents. ▶ [youtu.be/yIxAG7yS1I4](https://youtu.be/yIxAG7yS1I4) · [Read the guide](05-first-detection-rule.md)

**Sources:** [KQL overview](https://learn.microsoft.com/kusto/query/) · [KQL quick reference](https://learn.microsoft.com/kusto/query/kql-quick-reference)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
