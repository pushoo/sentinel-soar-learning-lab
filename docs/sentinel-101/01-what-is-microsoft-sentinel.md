# What Is Microsoft Sentinel? SIEM Explained

> **Sentinel 101 · Episode 01** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> What a SIEM does, what Microsoft Sentinel adds, and how one brute-force story runs through this whole lab.

▶ **Watch:** [youtu.be/bky22YoXBSE](https://youtu.be/bky22YoXBSE) · **Series:** [Sentinel 101](README.md) · **Lab files:** [`docs/architecture.md`](../architecture.md), guide [01](../01-sentinel-workspace.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    C["📥 Collect<br/>logs into one place"] --> D["🔎 Detect<br/>rules find patterns"] --> I["🕵️ Investigate<br/>incidents, entities"] --> R["⚡ Respond<br/>automation, playbooks"]
    classDef s fill:#deecf9,stroke:#0078d4,color:#000;
    class C,D,I,R s;
```
*Collect, detect, investigate, respond: the four jobs of a modern SIEM with SOAR.*

---

## Start with a question

37 failed sign-ins hit one account from one IP, then a successful sign-in. Which tool is built to notice that pattern across your logs and open an incident?

- **A.** A firewall
- **B.** A SIEM such as Microsoft Sentinel
- **C.** An antivirus agent
- **D.** A password manager

Hold your answer.

---

## 1. What a SIEM is

A **SIEM** (Security Information and Event Management) gathers logs from many sources, keeps them searchable, runs **detection rules** over them, and turns matches into **alerts and incidents** for analysts.

**Microsoft Sentinel** is Microsoft's cloud-native SIEM, with built-in **SOAR** (automation rules and Logic Apps playbooks). Its data lives in an **Azure Monitor Log Analytics workspace**, and you query it with **KQL**.

| Job | In Sentinel | In this lab |
|---|---|---|
| Collect | Data connectors, Logs Ingestion API | `signins.csv` → `SignInDemo_CL` |
| Detect | Analytics rules (KQL) | "Brute force then success" |
| Investigate | Incidents, entities, hunting | Account + IP on the incident |
| Respond | Automation rules, playbooks | Playbook raises it to High |

---

## 2. The everyday analogy: a building's security desk

Cameras, door badges and alarms all feed one **security desk** (**collect**). The guard knows what "wrong" looks like: *the same badge failing ten times, then working* (**detect**). They pull up the footage (**investigate**) and lock the door or call someone (**respond**). Sentinel is that desk, for your logs.

---

## 3. The story this series follows

```mermaid
flowchart TB
    G["make_signins.py<br/>37 failures + 1 success from 185.220.101.45"] --> LA["Logic App<br/>sends the CSV"]
    LA --> T[("SignInDemo_CL")]
    T --> AR["Analytics rule<br/>KQL every 5 minutes"]
    AR --> INC{{"Incident · Medium"}}
    INC --> PB["Playbook<br/>BadIPs match → High"]
    PB --> SOAR["Shuffle + TheHive<br/>case, verdict, close"]
```
*One synthetic attack, followed from a CSV row to a closed incident.*

Every episode in this series zooms in on one box.

---

## 4. Where you use Sentinel: the Defender portal

Microsoft is moving the Sentinel experience from the Azure portal to the **Microsoft Defender portal**. The retirement date for managing Sentinel in the Azure portal was extended to **March 31, 2027**; after that, Sentinel is used in the Defender portal only. This lab does its Sentinel work in the Defender portal (guide 01), so what you learn stays current.

The **data** doesn't move: it stays in your Log Analytics workspace, wherever you click.

---

## 5. The answer, and three facts to remember

**A SIEM such as Microsoft Sentinel. Answer B.**

- **A.** A firewall sees network traffic, not your sign-in logs over time.
- **C.** Antivirus protects one machine.
- **D.** A password manager stores passwords; it doesn't watch logs.

```mermaid
flowchart LR
    F1["1️⃣ SIEM = collect,<br/>detect, investigate"] --- F2["2️⃣ Sentinel adds SOAR:<br/>automation + playbooks"] --- F3["3️⃣ Data in Log Analytics,<br/>work in Defender portal"]
```
*Three facts to remember from Episode 01.*

---

## 6. Quick practice (answers below)

**Q1.** Which query language does Sentinel use?

A. SQL · B. SPL · C. KQL · D. GraphQL

**Q2.** Where is Sentinel's data stored?

**Q3.** Which part of Sentinel turns a KQL match into an incident?

<details>
<summary><b>Show answers</b></summary>

- **Q1: C.** Kusto Query Language.
- **Q2:** In an Azure Monitor **Log Analytics workspace** (in this lab, `law-soc-lab`).
- **Q3:** An **analytics rule** (Episode 05).

</details>

---

## Try it yourself (5 minutes)

1. Open [`docs/architecture.md`](../architecture.md) and find the four jobs (collect, detect, investigate, respond) in the diagram.
2. Run `python3 data/generators/make_signins.py` and read the line it prints: that's the attack you'll catch.

---

## What's next

**Episode 02: Log Analytics Workspace and Sentinel Pricing.** Where the data lives and what it costs. ▶ [youtu.be/Zn8vIYr_MZI](https://youtu.be/Zn8vIYr_MZI) · [Read the guide](02-workspace-and-pricing.md)

**Sources:** [What is Microsoft Sentinel?](https://learn.microsoft.com/azure/sentinel/overview) · [Sentinel in the Defender portal](https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal) · [What's new: Azure portal retirement date](https://learn.microsoft.com/azure/sentinel/whats-new)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
