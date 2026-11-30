# Consumption vs Standard: Logic Apps Pricing Explained

> **Logic Apps 101 · Episode 02** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> The two ways to host a Logic App, how each one is billed, and why this lab uses Consumption.

▶ **Watch:** [youtu.be/p0GgjMBDTDg](https://youtu.be/p0GgjMBDTDg) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`logic-apps/`](../../logic-apps/), guide [02](../02-ingest-logic-app.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft. Prices change: always check the official pricing page before you build.

```mermaid
flowchart TB
    Q{"How often does<br/>the workflow run?"}
    Q -->|"Now and then<br/>(a lab, a playbook)"| C["Consumption<br/>pay per action run"]
    Q -->|"All day, many workflows,<br/>private network"| S["Standard<br/>pay for a reserved plan"]
    classDef c fill:#dff6dd,stroke:#107c10,color:#000;
    classDef s fill:#deecf9,stroke:#0078d4,color:#000;
    class C c;
    class S s;
```
*One question decides most of it: how much does the workflow actually run?*

---

## Start with a question

You are building a home SOC lab. Two Logic Apps run a few times a day when you send a CSV, and one playbook runs when an incident opens. Which hosting option keeps the bill closest to zero?

- **A.** Standard, on the smallest Workflow Service Plan
- **B.** Consumption
- **C.** Standard, in an App Service Environment
- **D.** It makes no difference

Hold your answer.

---

## 1. Two hosting models, one designer

Both options use the same designer, the same triggers and actions, and the same JSON workflow language. What changes is **where the workflow runs** and **how you pay**.

| | **Consumption** | **Standard** |
|---|---|---|
| Runs in | Multitenant Azure Logic Apps (shared) | Single-tenant Azure Logic Apps (your own plan) |
| Workflows per Logic App | **One** | **One or many** |
| How you pay | Per execution of each trigger and action | A hosting plan with a fixed price, whether it runs or not |
| Built-in actions | An initial number are free per subscription, then metered | Included in the plan |
| Private networking | Limited | VNet integration and private endpoints |
| Local development | Portal only | Also VS Code, as a project in source control |
| Stateless workflows | No | Yes (stateful or stateless) |

---

## 2. The everyday analogy: taxi vs leased car

```mermaid
flowchart TB
    subgraph Taxi["🚕 Consumption = taxi"]
        direction LR
        T1["Take a ride"] --> T2["Pay for that ride"] --> T3["No ride, no bill"]
    end
    subgraph Lease["🚗 Standard = leased car"]
        direction LR
        L1["Pay every month"] --> L2["Drive as much as you like"] --> L3["Parked car still costs"]
    end
    Taxi ~~~ Lease
```
*Few trips: take a taxi. Driving all day: lease the car.*

A lab that runs a handful of times a day is a few taxi rides. A production integration that runs thousands of times an hour, behind a private network, is a car you drive all day.

---

## 3. How Consumption is billed

```mermaid
flowchart LR
    R(["One run"]) --> TR["Trigger<br/>metered"]
    TR --> B["Built-in actions<br/>Compose, Select, HTTP…"]
    TR --> M["Managed connector calls<br/>e.g. Microsoft Sentinel"]
    B --> F{"Inside the free<br/>built-in allowance?"}
    F -->|yes| Z["$0"]
    F -->|no| P["Actions price"]
    M --> CP["Connector price per call"]
```
*Every trigger, action and connector call in a run is counted.*

Three things to know:

1. **Every execution is metered**, whether the run succeeds or fails.
2. **Built-in operations** (HTTP, Response, Compose, loops, conditions) have an initial free number per subscription. Above that they follow the Actions price.
3. **Managed connector calls** (like the Microsoft Sentinel connector in a playbook) are billed per call at the Standard or Enterprise connector rate.

> A run that is never triggered costs nothing. That is why a lab fits Consumption so well.

---

## 4. How Standard is billed

Standard runs on a **Workflow Service Plan** (or an App Service Environment v3). You pick a tier, and you pay for that compute every hour it exists, even when nothing runs.

In return you get:

- **Many workflows in one Logic App**, sharing one managed identity and one set of settings.
- **Built-in operations included**, so high-volume workflows do not pay per action.
- **Networking**: VNet integration and private endpoints, for playbooks that must reach private resources.
- **Stateless workflows** for very fast, short runs (but see section 5).

Stateful workflows also make storage transactions, billed by Azure Storage.

---

## 5. What this means for Sentinel playbooks

Microsoft Sentinel can run playbooks built on **either** model.

| Point | Consumption | Standard |
|---|---|---|
| "Playbook with incident trigger" wizard | Creates this type | Start from **Blank playbook** |
| Each workflow appears in Sentinel as | The Logic App name | `<Logic App> / <workflow>` |
| Stateless workflows | n/a | **Not supported** for Sentinel playbooks |
| Reach private resources | Harder | Use Standard |

---

## 6. Why this lab uses Consumption

```mermaid
flowchart TB
    A["la-ingest-signins<br/>a few runs a day"] --> C(["Consumption"])
    B["la-ingest-pii<br/>a few runs a day"] --> C
    P1["la-pb-ip-enrich<br/>once per incident"] --> C
    P2["la-pb-pii-route<br/>once per incident"] --> C
    C --> K["Cost: a few cents at most,<br/>often covered by free credit"]
```
*Four small workflows that run a few times a day: the taxi wins.*

Every Logic App in this repo is **Consumption**, created in `rg-soc-lab`. Deleting the resource group at the end removes all of them at once ([guide 06](../06-dry-run-and-cleanup.md)).

---

## 7. The answer, and three facts to remember

**Consumption. Answer B.**

- **A** and **C** charge for a reserved plan every hour, even while the lab sits idle.
- **D** is wrong: the billing models are completely different.

```mermaid
flowchart LR
    F1["1️⃣ Consumption<br/>pay per execution"] --- F2["2️⃣ Standard<br/>pay for a plan,<br/>many workflows"] --- F3["3️⃣ Sentinel playbooks<br/>work on both,<br/>stateful only"]
```
*Three facts to remember from Episode 02.*

---

## 8. Quick practice (answers below)

**Q1.** How many workflows can a Consumption Logic App contain?

A. One · B. Two · C. Ten · D. Unlimited

**Q2.** A playbook must call an API that is only reachable inside a private VNet. Which model fits better?

A. Consumption · B. Standard

**Q3.** True or false: a Consumption Logic App that never runs still costs money every hour.

<details>
<summary><b>Show answers</b></summary>

- **Q1: A.** One Logic App, one workflow. Standard can hold many.
- **Q2: B.** Standard supports VNet integration and private endpoints.
- **Q3: False.** No trigger, no execution, no bill.

</details>

---

## Try it yourself (5 minutes)

1. Azure portal → **Logic apps** → open `la-ingest-signins` → **Overview**. Find **Plan type: Consumption**.
2. **Cost Management → Cost analysis**, scope `rg-soc-lab`, group by **Resource**. Find the Logic App line.
3. Set a **budget alert** on the resource group (for example $5, email at 50%) if you have not already.

---

## What's next

**Episode 03: Logic App Triggers.** HTTP request, schedule and events: the three ways a run starts. ▶ [youtu.be/4r1blb4qmwE](https://youtu.be/4r1blb4qmwE) · [Read the guide](03-triggers.md)

**Sources:** [Azure Logic Apps pricing](https://azure.microsoft.com/pricing/details/logic-apps/) · [Usage metering and billing](https://learn.microsoft.com/azure/logic-apps/logic-apps-pricing) · [Logic Apps for Sentinel playbooks](https://learn.microsoft.com/azure/sentinel/automation/logic-apps-playbooks)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
