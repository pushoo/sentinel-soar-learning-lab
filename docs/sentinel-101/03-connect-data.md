# Connect Data: Content Hub and Data Connectors

> **Sentinel 101 · Episode 03** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> How data gets into Sentinel: ready-made solutions from the Content hub, data connectors, and, for this lab, a custom table fed through a data collection rule.

▶ **Watch:** [youtu.be/1DaMubbs-4Q](https://youtu.be/1DaMubbs-4Q) · **Series:** [Sentinel 101](README.md) · **Lab files:** guide [01](../01-sentinel-workspace.md), [`sentinel/dcr/`](../../sentinel/dcr/), [`data/schema/`](../../data/schema/)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    CH["🛒 Content hub<br/>install a solution"] --> DC["🔌 Data connectors<br/>Entra ID, Defender XDR, firewalls…"]
    CH --> AR["Analytics rules"]
    CH --> WB["Workbooks"]
    CH --> PB["Playbooks"]
    API["🧾 Your own data<br/>Logs Ingestion API"] --> DCR["Data collection rule<br/>+ KQL transform"] --> T[("Custom table _CL")]
```
*Two doors in: ready-made solutions, or your own data through a DCR.*

---

## Start with a question

Your logs come from a tool that has no Sentinel connector, so you'll send them yourself as JSON. What do you need in Sentinel's workspace?

- **A.** A workbook
- **B.** A custom table plus a data collection rule (DCR), and something that calls the Logs Ingestion API
- **C.** An automation rule
- **D.** A watchlist

Hold your answer.

---

## 1. Content hub

The **Content hub** is Sentinel's catalogue. A **solution** is a bundle for one product or scenario: its data connector, plus analytics rules, workbooks, hunting queries and playbooks. Install the solution, then switch on the parts you want.

---

## 2. The everyday analogy: an app store vs building your own app

The **Content hub** is an app store: install a ready-made app for a well-known product. When nobody has built one for your device, you build your own (**custom table + DCR**) and plug it in yourself.

---

## 3. Data connectors

A **data connector** brings one source's logs into the workspace: Microsoft sources (Entra ID, Defender XDR, Azure activity) with a few clicks, others through agents, APIs or syslog. Each connector page shows which tables it fills and whether data is arriving.

> Watch the volume. A busy connector can send GBs a day and use up the free trial fast (Episode 02).

---

## 4. The lab's way in: a custom table

The lab's CSV has no connector, so it uses the supported custom route:

```mermaid
flowchart LR
    CSV["signins.csv"] --> LA["Logic App<br/>JSON rows"]
    LA -->|"Logs Ingestion API<br/>stream Custom-SignInDemo_CL"| DCR["dcr-signin-demo<br/>transform"]
    DCR --> T[("SignInDemo_CL")]
```
*The DCR decides which stream goes to which table, and reshapes it on the way in.*

| Step | Where |
|---|---|
| Create table **SignInDemo** (portal adds `_CL`) with a new DCR | Workspace → **Tables → Create → New custom log (DCR-based)** |
| Upload a sample so the wizard learns the columns | `data/schema/signins.sample.json` |
| Paste the transform | `sentinel/dcr/signins-transform.kql` |
| Note the DCR's immutable ID and ingestion endpoint | Guide 01, section 1.3 |

---

## 5. Transform before you pay to store it

```kusto
source
| where isnotempty(UserPrincipalName) and isnotempty(IPAddress)
| extend TimeGenerated = todatetime(TimeGenerated)
| extend ResultType = toint(ResultType)
| extend UserPrincipalName = tolower(UserPrincipalName)
```

`source` is the incoming data. Rows without a user or IP are **dropped before storage**, types are fixed, and user names are lower-cased so joins match later.

> Why not the old "Azure Log Analytics Data Collector" connector? It uses the legacy HTTP Data Collector API. The supported route is the Logs Ingestion API with a DCR.

---

## 6. The answer, and three facts to remember

**A custom table + DCR, fed through the Logs Ingestion API. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Content hub =<br/>solutions bundle"] --- F2["2️⃣ Connector =<br/>one source in"] --- F3["3️⃣ Custom data:<br/>table + DCR + API"]
```
*Three facts to remember from Episode 03.*

---

## 7. Quick practice (answers below)

**Q1.** What does the portal add to a custom table's name?

**Q2.** In a DCR transform, what does `source` refer to?

**Q3.** Besides a data connector, name two things a Content hub solution can include.

<details>
<summary><b>Show answers</b></summary>

- **Q1:** The suffix `_CL` (custom log).
- **Q2:** The incoming rows, before they're stored.
- **Q3:** Any two of: analytics rules, workbooks, hunting queries, playbooks.

</details>

---

## Try it yourself (15 minutes)

1. Follow guide 01, section 1.2 to create `SignInDemo_CL` with the sample file and transform.
2. Write down the ingestion URL (keep it out of git).
3. Browse the **Content hub** and open the Microsoft Entra ID solution: list what it would install.

---

## What's next

**Episode 04: KQL for Beginners.** Catch the brute-force attack with a query. ▶ [youtu.be/GHgq_vHCI54](https://youtu.be/GHgq_vHCI54) · [Read the guide](04-kql-for-beginners.md)

**Sources:** [Discover and manage Sentinel content (Content hub)](https://learn.microsoft.com/azure/sentinel/sentinel-solutions-deploy) · [Logs Ingestion API overview](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) · [Data collection transformations](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-transformations)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
