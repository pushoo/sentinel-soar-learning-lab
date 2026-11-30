# Log Analytics Workspace and Sentinel Pricing

> **Sentinel 101 · Episode 02** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Create the workspace Sentinel sits on, understand what you pay for, and keep a home lab at (nearly) zero.

▶ **Watch:** [youtu.be/Zn8vIYr_MZI](https://youtu.be/Zn8vIYr_MZI) · **Series:** [Sentinel 101](README.md) · **Lab files:** guide [00](../00-prerequisites.md), guide [01](../01-sentinel-workspace.md)

> Learning lab. Prices and offers change: always check the official pricing page before you build.

```mermaid
flowchart TB
    RG["Resource group<br/>rg-soc-lab"] --> W[("Log Analytics workspace<br/>law-soc-lab")]
    W --> S["Microsoft Sentinel<br/>enabled on the workspace"]
    W --> TB1["Tables<br/>SignInDemo_CL, PIIFindings_CL,<br/>SecurityIncident…"]
```
*Sentinel is switched on for a workspace. The workspace holds the data.*

---

## Start with a question

You've just enabled Sentinel on a brand-new workspace and you'll send a few kilobytes of CSV a day for a month. What will ingestion cost during that month?

- **A.** The full pay-as-you-go price per GB
- **B.** Nothing for up to 10 GB/day, thanks to the 31-day free trial
- **C.** The 100 GB/day commitment tier
- **D.** A one-off licence fee

Hold your answer.

---

## 1. The workspace

A **Log Analytics workspace** is the database Sentinel reads and writes. Each data source lands in a **table**; you query tables with KQL.

```bash
az group create --name rg-soc-lab --location canadacentral
az monitor log-analytics workspace create -g rg-soc-lab -n law-soc-lab -l canadacentral
```

Then: **Microsoft Sentinel → Create → law-soc-lab → Add**, and connect the workspace to the Defender portal (guide 01).

---

## 2. The everyday analogy: a storage unit and a security guard

The **workspace** is the storage unit: you pay for what you put in it and how long you keep it. **Sentinel** is the guard you hire to watch it. Lots of boxes (data) means a bigger bill, so you choose carefully what goes in.

---

## 3. What you pay for

| Item | How it's billed |
|---|---|
| **Analytics tier ingestion** | Per GB ingested (pay-as-you-go), or a daily **commitment tier** for a discount |
| **Retention** | Analytics-tier data is retained at no charge for the first 90 days once Sentinel is enabled; longer costs extra |
| **Data lake tier** | A cheaper tier for long-term or high-volume data; querying it is billed separately |
| **Automation** | Logic Apps playbooks bill per execution (Logic Apps 101, Episode 02) |

Commitment tiers start at **100 GB per day**, which is far beyond a home lab.

---

## 4. The free trial

```mermaid
flowchart LR
    E["Enable Sentinel<br/>on a workspace"] --> T["31-day trial<br/>first 10 GB/day free"]
    T --> A["After 31 days<br/>pay-as-you-go"]
    T -.-> N["Still billed:<br/>automation, data lake charges"]
```
*The trial waives Log Analytics ingestion and Sentinel analysis up to 10 GB/day.*

- The first **10 GB/day** ingested into the analytics tier is free for **31 days**.
- The trial is limited to **20 workspaces per Azure tenant**.
- Automation and data lake charges still apply during the trial.

This lab's CSVs are a few kilobytes, so even after the trial the ingestion cost rounds to cents.

---

## 5. Keep the lab cheap

| Habit | Why |
|---|---|
| One resource group, `rg-soc-lab` | Cleanup is one command (Episode 10) |
| **Budget alert**, e.g. $5 with email at 50% | You hear about surprises early |
| **DCR transforms** drop and reshape data before it's stored | You don't pay to keep what you'd filter later (Episode 03) |
| Don't connect big sources "just to see" | Some connectors send GBs a day |

---

## 6. The answer, and three facts to remember

**Nothing up to 10 GB/day for 31 days. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Workspace holds data,<br/>Sentinel analyses it"] --- F2["2️⃣ Pay per GB<br/>(or commitment tier)"] --- F3["3️⃣ Trial: 10 GB/day free<br/>for 31 days"]
```
*Three facts to remember from Episode 02.*

---

## 7. Quick practice (answers below)

**Q1.** Where does a custom table such as `SignInDemo_CL` live?

**Q2.** What is the smallest standard commitment tier?

**Q3.** Name one cost that the free trial does **not** cover.

<details>
<summary><b>Show answers</b></summary>

- **Q1:** In the Log Analytics workspace `law-soc-lab`.
- **Q2:** **100 GB per day.**
- **Q3:** Automation (Logic Apps runs), or data lake charges.

</details>

---

## Try it yourself (10 minutes)

1. Create `rg-soc-lab` and `law-soc-lab`, then enable Sentinel. Look for the free-trial banner.
2. **Cost Management → Budgets → Add**: $5 on `rg-soc-lab`, email at 50%.
3. In Sentinel settings, find the trial's end date and put it in your calendar.

---

## What's next

**Episode 03: Connect Data.** Content hub, data connectors and a custom table. ▶ [youtu.be/1DaMubbs-4Q](https://youtu.be/1DaMubbs-4Q) · [Read the guide](03-connect-data.md)

**Sources:** [Plan costs and understand Sentinel billing](https://learn.microsoft.com/azure/sentinel/billing) · [Microsoft Sentinel pricing](https://azure.microsoft.com/pricing/details/microsoft-sentinel/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
