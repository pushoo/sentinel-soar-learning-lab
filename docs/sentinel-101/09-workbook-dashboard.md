# Build a Workbook Dashboard with KQL

> **Sentinel 101 · Episode 09** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Turn KQL into a dashboard: a time range picker, the attack over time, top attacking IPs, and incidents by severity.

▶ **Watch:** [youtu.be/qkf5jS9THj4](https://youtu.be/qkf5jS9THj4) · **Series:** [Sentinel 101](README.md) · **Lab files:** [`SignInDemo_CL` queries](../../sentinel/analytics/), [use case 2](../use-cases/02-pii-exposure.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    P["⏱️ Parameter: TimeRange"] --> Q1["Sign-ins over time<br/>timechart"]
    P --> Q2["Top failing IPs<br/>bar chart"]
    P --> Q3["Incidents by severity<br/>pie chart"]
```
*One parameter at the top drives every chart below it.*

---

## Start with a question

You want a chart where the brute-force burst stands out as a spike. Which KQL ending draws it?

- **A.** `| take 10`
- **B.** `| summarize count() by bin(TimeGenerated, 1m), ResultType | render timechart`
- **C.** `| project IPAddress`
- **D.** `| join SecurityIncident`

Hold your answer.

---

## 1. The everyday analogy: a car dashboard

You don't read the engine's log file while driving. The dashboard turns numbers into a speedometer and warning lights. A **workbook** does that for your SOC.

---

## 2. Create the workbook

Sentinel → **Workbooks → Add workbook → Edit**. Then add, in order:

1. **Parameters** → a *Time range picker* named `TimeRange` (default: last 4 hours).
2. **Query** items, each with a KQL query, its time range set to `TimeRange`, and a visualization.
3. **Save** as "SOC Lab overview" in `rg-soc-lab`.

---

## 3. Three queries

**Sign-ins over time (timechart)**

```kusto
SignInDemo_CL
| summarize SignIns = count() by bin(TimeGenerated, 1m),
            Result = iff(ResultType == 0, "Success", "Failure")
| render timechart
```

The 37 failures arrive within about two minutes, so they show as a sharp spike against the normal sign-ins.

**Top failing IPs (bar chart)**

```kusto
SignInDemo_CL
| where ResultType == 50126
| summarize Failures = count() by IPAddress
| top 10 by Failures
| render barchart
```

**Incidents by severity (pie chart)**

```kusto
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| summarize Incidents = count() by Severity
| render piechart
```

`SecurityIncident` keeps a row for every change to an incident, so `arg_max(TimeGenerated, *) by IncidentNumber` keeps only the **latest** version of each one before counting.

---

## 4. Lay it out

```mermaid
flowchart TB
    subgraph WB["📊 SOC Lab overview"]
        direction TB
        R1["TimeRange picker"]
        R2["Sign-ins over time · full width"]
        R3["Top failing IPs · half width"] ~~~ R4["Incidents by severity · half width"]
        R1 ~~~ R2 ~~~ R3
    end
```

Set each query item's **width** under *Advanced settings* to put the two smaller charts side by side.

---

## 5. Check it against what you know

After running both use cases you know the answers in advance:

| Chart | Expected |
|---|---|
| Top failing IPs | `185.220.101.45` with **37** |
| Incidents by severity | Use case 1: one incident (High after the playbook); use case 2: 2 High, 2 Medium, 1 Low, 1 Informational |

If the dashboard disagrees, the query is wrong, not the data.

---

## 6. The answer, and three facts to remember

**Answer B.** `bin()` buckets by minute, and `render timechart` draws the spike.

```mermaid
flowchart LR
    F1["1️⃣ Workbook =<br/>KQL + visuals"] --- F2["2️⃣ One TimeRange<br/>parameter drives all"] --- F3["3️⃣ SecurityIncident:<br/>arg_max for latest"]
```
*Three facts to remember from Episode 09.*

---

## 7. Quick practice (answers below)

**Q1.** Why use `bin(TimeGenerated, 1m)` instead of grouping by raw `TimeGenerated`?

**Q2.** What happens if you count `SecurityIncident` rows without `arg_max`?

**Q3.** Can a workbook change an incident's severity?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** Raw timestamps are almost all different. Bins group them into one point per minute.
- **Q2:** You count every update, so incidents that changed several times are counted several times.
- **Q3:** No. Workbooks only display (Episode 07).

</details>

---

## Try it yourself (20 minutes)

1. Build the workbook with the three queries.
2. Post a fresh `signins.csv`, set TimeRange to the last hour, and find the spike.
3. Run use case 2 and check the pie chart against section 5.

---

## What's next

**Episode 10: What's Next for Sentinel, plus Lab Cleanup.** ▶ [youtu.be/slo-I0ywUzY](https://youtu.be/slo-I0ywUzY) · [Read the guide](10-whats-next-and-cleanup.md)

**Sources:** [Visualize data with workbooks](https://learn.microsoft.com/azure/sentinel/monitor-your-data) · [SecurityIncident table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/securityincident) · [render operator](https://learn.microsoft.com/kusto/query/render-operator)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
