# Automation Rules vs Playbooks vs Workbooks

> **Sentinel 101 · Episode 07** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Three Sentinel features with similar names and very different jobs: one routes, one acts, one shows.

▶ **Watch:** [youtu.be/HNaWbUkwQTg](https://youtu.be/HNaWbUkwQTg) · **Series:** [Sentinel 101](README.md) · **Lab files:** guide [04](../04-playbooks.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    INC{{"Incident created"}} --> AR["🚦 Automation rule<br/>route: tag, assign, run playbook"]
    AR --> PB["🤖 Playbook<br/>act: call other systems"]
    LOGS[("Workspace data")] --> WB["📊 Workbook<br/>show: charts and tables"]
```
*Automation rules decide, playbooks do, workbooks display.*

---

## Start with a question

You want every incident from the PII rule to be tagged `pii` and assigned to the privacy analyst. No outside system is involved. What is the simplest tool?

- **A.** A playbook
- **B.** An automation rule
- **C.** A workbook
- **D.** A notebook

Hold your answer.

---

## 1. The everyday analogy: a hospital

The **triage nurse** (automation rule) reads each arrival and sends them to the right place. The **specialist** (playbook) does the procedure, even calling the lab or pharmacy. The **wall board** (workbook) shows how many patients are waiting and where.

---

## 2. Side by side

| | **Automation rule** | **Playbook** | **Workbook** |
|---|---|---|---|
| Built with | Sentinel settings, no code | Azure Logic Apps | KQL + Azure Monitor workbooks |
| Starts when | An incident is created or updated, or an alert is created | An automation rule (or a person) runs it | Someone opens it |
| Can | Tag, assign, change status/severity, run playbooks | Anything a Logic App can reach: APIs, email, Teams, other tools | Show charts, tables, parameters |
| Changes data? | Incident fields only | Yes, inside and outside Sentinel | No |
| In this lab | "Enrich brute-force incidents", "Route PII incidents" | `la-pb-ip-enrich`, `la-pb-pii-route` | Episode 09 |

The key difference: automation rules only take actions built into Sentinel; playbooks reach outside it.

---

## 3. Automation rules in this lab

| Rule | Trigger | Condition | Actions | Order |
|---|---|---|---|---|
| Enrich brute-force incidents | Incident **created** | Analytics rule name contains "Brute force" | Run `la-pb-ip-enrich`; tag `auto-enriched` | 1 |
| Route PII incidents | Incident **created** | Analytics rule name contains "PII exposure" | Run `la-pb-pii-route`; tag `auto-enriched` | 2 |

Rules run in order, lowest number first. And trigger on **created**, not updated: Shuffle updates incidents later, and an "updated" trigger would loop.

---

## 4. How they work together

```mermaid
sequenceDiagram
    autonumber
    participant R as Analytics rule
    participant S as Sentinel
    participant AR as Automation rule
    participant PB as Playbook
    R->>S: Incident created (Medium)
    S->>AR: Conditions match "Brute force"
    AR->>PB: Run la-pb-ip-enrich
    AR->>S: Add tag auto-enriched
    PB->>S: Severity High, tag malicious-ip, comment
```
*The rule never "knows" about the playbook. The automation rule connects them.*

---

## 5. Where notebooks fit

**Notebooks** (Jupyter) are for threat hunters and data scientists who need code and custom analysis. They're not used in this lab.

---

## 6. The answer, and three facts to remember

**An automation rule. Answer B.** Tag and assign are built-in actions, so you don't need a playbook.

```mermaid
flowchart LR
    F1["1️⃣ Automation rule<br/>= route, no code"] --- F2["2️⃣ Playbook<br/>= act beyond Sentinel"] --- F3["3️⃣ Workbook<br/>= visualise"]
```
*Three facts to remember from Episode 07.*

---

## 7. Quick practice (answers below)

**Q1.** Which one can post a message to Teams?

**Q2.** Two automation rules match the same incident, with order 1 and 2. Which runs first?

**Q3.** Can a workbook close an incident?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** A **playbook** (through the Teams connector).
- **Q2:** Order **1**: lowest number first.
- **Q3:** No. Workbooks only display data.

</details>

---

## Try it yourself (10 minutes)

1. Create an automation rule: incident **created**, rule name contains "PII exposure", add tag `pii`. No playbook.
2. Run use case 2 and check the tag on the six new incidents.
3. Open **Automation** and compare the rule list with the table in section 3.

---

## What's next

**Episode 08: Build Your First Playbook.** The response side, step by step. ▶ [youtu.be/SYzhfloBA58](https://youtu.be/SYzhfloBA58) · [Read the guide](08-first-playbook.md)

**Sources:** [Automation in Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/automation) · [Understand automation options (Microsoft Learn training)](https://learn.microsoft.com/training/modules/implement-automation-rules-playbooks-sentinel/2-understand-automation-options) · [Compare playbooks, workbooks and notebooks](https://learn.microsoft.com/azure/sentinel/resources)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
