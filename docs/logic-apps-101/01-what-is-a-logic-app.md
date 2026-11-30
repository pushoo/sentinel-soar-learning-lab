# What Is a Logic App? Azure Workflows Explained

> **Logic Apps 101 · Episode 01** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Learn what a Logic App is, how a trigger and its actions fit together, and where the two Logic Apps in this lab sit.

▶ **Watch:** [youtu.be/dQnlrZtfzyk](https://youtu.be/dQnlrZtfzyk) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`logic-apps/`](../../logic-apps/), [`playbooks/`](../../playbooks/), guides [02](../02-ingest-logic-app.md) and [04](../04-playbooks.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    T(["⚡ Trigger<br/>something happens"]) --> A1["Action 1"] --> A2["Action 2"] --> A3["Action 3"] --> R(["✅ Result"])
    classDef trig fill:#fff4ce,stroke:#c19c00,color:#000;
    classDef act fill:#deecf9,stroke:#0078d4,color:#000;
    classDef res fill:#dff6dd,stroke:#107c10,color:#000;
    class T trig;
    class A1,A2,A3 act;
    class R res;
```
*A Logic App in one picture: one trigger starts it, then actions run in order.*

---

## Start with a question

A SOC team wants a response to start **by itself** the moment Microsoft Sentinel creates an incident. They do not want to write an app or look after a server. What should run that response?

- **A.** An Azure Function
- **B.** A Logic App (a Sentinel playbook)
- **C.** A KQL analytics rule
- **D.** A data collection rule

Hold your answer. By the end of this page you will know why, and you will have seen the real one in this lab.

---

## 1. What a Logic App is

A **Logic App** is Azure's service for building **automated workflows** without running your own servers. You draw the steps in a visual designer (or write them as JSON), and Azure runs them for you every time the workflow is started.

Every Logic App is built from just two kinds of block:

| Block | What it does | Lab example |
|---|---|---|
| **Trigger** | The *when*. One per workflow. It decides when a run starts. | "When a CSV is posted" (HTTP request) |
| **Action** | The *what*. As many as you need, run in order. | Split lines, build rows, call an API, reply |

Everything else (conditions, loops, expressions, connections) is just a smarter way of arranging actions.

---

## 2. The everyday analogy: a coffee-shop order ticket

```mermaid
flowchart TB
    subgraph Shop["☕ Coffee shop"]
        direction LR
        C(["Customer orders"]) --> B1["Grind beans"] --> B2["Pull espresso"] --> B3["Steam milk"] --> D(["Hand over cup"])
    end
    subgraph Azure["⚙️ Logic App"]
        direction LR
        T(["Trigger"]) --> X1["Action"] --> X2["Action"] --> X3["Action"] --> O(["Output"])
    end
    C -. is like .-> T
    D -. is like .-> O
```
*The order is the trigger. The barista's steps are the actions. The cup is the result.*

The barista does not stand there making coffee all day "just in case". Nothing happens until an order arrives, and then the same steps run in the same order, every time. A Logic App works the same way:

- **Nothing runs until the trigger fires.** No order, no work (and on the Consumption plan, no bill).
- **The steps are fixed and repeatable.** The same input always goes through the same path.
- **Every order is written down.** Each run is saved in **run history**, so you can see exactly which step worked and which one failed (Episode 07).

---

## 3. Anatomy of a run

```mermaid
sequenceDiagram
    autonumber
    participant S as Source (you, a schedule, Sentinel)
    participant L as Logic App
    participant API as Other service (API / connector)
    participant H as Run history
    S->>L: Trigger fires (HTTP call, timer, event)
    L->>L: Action 1, Action 2 … (data flows step to step)
    L->>API: Call another service
    API-->>L: Response
    L-->>S: Optional reply
    L->>H: Every input and output saved
```
*One run, start to finish: trigger, actions, outside calls, and a record of everything.*

Three things to notice:

1. **Data flows forward.** Each action can use the output of any action before it. This is called *dynamic content* (Episode 05).
2. **Logic Apps talk to other services** through **connectors** (prebuilt, like Microsoft Sentinel or Office 365) or a plain **HTTP** action for any REST API.
3. **Signing in without passwords.** A Logic App can have a **managed identity**, so it can call Azure APIs without a secret stored anywhere (Episode 06).

---

## 4. Three ways to start a Logic App

| Trigger type | When it fires | Use it for |
|---|---|---|
| **Request (HTTP)** | Someone calls its URL | Pushing data in, webhooks |
| **Recurrence (schedule)** | Every N minutes / hours / days | Polling, nightly jobs |
| **Event / connector** | Another service says "something happened" | A Sentinel incident is created |

Both kinds that matter for this lab are in the table: the ingest Logic App uses **Request**, and the playbook uses a **Sentinel event**. Episode 03 goes through each one.

---

## 5. The real thing: Logic App 1 in this lab

Open [`logic-apps/ingest-signins/workflow.json`](../../logic-apps/ingest-signins/workflow.json). It has one trigger and five actions:

```mermaid
flowchart TD
    T(["⚡ When_a_CSV_is_posted<br/><i>Request · HTTP</i>"]) --> A1["Lines<br/><i>Compose</i><br/>split the CSV text into lines"]
    A1 --> A2["Non_empty_lines<br/><i>Filter array</i><br/>drop blank lines"]
    A2 --> A3["Rows<br/><i>Select</i><br/>turn each line into a JSON row"]
    A3 --> A4["Send_to_Logs_Ingestion_API<br/><i>HTTP + managed identity</i>"]
    A4 --> A5(["Response<br/><i>reply to the caller</i>"])
    A4 -. rows land in .-> DB[("SignInDemo_CL<br/>Sentinel workspace")]
    classDef trig fill:#fff4ce,stroke:#c19c00,color:#000;
    classDef act fill:#deecf9,stroke:#0078d4,color:#000;
    classDef res fill:#dff6dd,stroke:#107c10,color:#000;
    class T trig;
    class A1,A2,A3,A4 act;
    class A5,DB res;
```
*`la-ingest-signins`: CSV in, rows into a Sentinel custom table.*

Read it top to bottom and it is just a recipe:

1. **Trigger:** `When_a_CSV_is_posted` gives the Logic App a URL. You POST `signins.csv` to it.
2. **`Lines` (Compose):** splits the text on new lines.
3. **`Non_empty_lines` (Filter array):** removes empty lines so no blank rows reach Sentinel.
4. **`Rows` (Select):** maps each CSV line to a JSON object with named columns.
5. **`Send_to_Logs_Ingestion_API` (HTTP):** posts the rows to the data collection rule, signed in with the Logic App's managed identity.
6. **`Response`:** tells the caller it worked.

**Why HTTP and not a ready-made connector?** The old "Azure Log Analytics Data Collector" connector uses the retired HTTP Data Collector API. The supported route is the **Logs Ingestion API**, called with HTTP and a managed identity. Full build steps: [guide 02](../02-ingest-logic-app.md).

---

## 6. Same service, second job: a Sentinel playbook

Here is the part that answers the opening question. A **Sentinel playbook is a Logic App**. The only difference is the trigger.

```mermaid
flowchart TB
    subgraph Ingest["Logic App 1 · data in"]
        direction LR
        I1(["Request trigger"]) --> I2["Compose / Filter / Select"] --> I3["HTTP → Logs Ingestion API"]
    end
    subgraph Sentinel["Microsoft Sentinel"]
        direction LR
        S1[("SignInDemo_CL")] --> S2["Analytics rule (KQL)"] --> S3{{"Incident"}} --> S4["Automation rule"]
    end
    subgraph Playbook["Logic App 2 · response (playbook)"]
        direction LR
        P1(["Sentinel incident trigger"]) --> P2["Get BadIPs watchlist"] --> P3["Compare incident IPs"] --> P4["Update incident"]
    end
    I3 --> S1
    S4 --> P1
```
*One service, two jobs: Logic App 1 feeds Sentinel, Logic App 2 responds to it.*

[`playbooks/la-pb-ip-enrich/workflow.json`](../../playbooks/la-pb-ip-enrich/workflow.json) starts with the **Microsoft Sentinel incident** trigger. When the automation rule calls it, it reads the `BadIPs` watchlist, pulls the IP entities from the incident, checks for a match and updates the incident. Nobody clicked anything. That is SOAR: the **R** for *response*. Episode 08 builds it step by step.

---

## 7. Where Logic Apps fit next to similar tools

| | **Logic Apps** | **Azure Functions** | **Power Automate** |
|---|---|---|---|
| Style | Low-code designer + JSON | Code you write (C#, Python, JS…) | Low-code designer |
| Built for | IT / integration workflows in Azure | Custom logic, heavy processing | Office and business-user automation |
| Lives in | Your Azure subscription | Your Azure subscription | Microsoft 365 / Power Platform |
| Sentinel playbooks? | **Yes, this is what they are** | Called *from* a playbook | No |

Rule of thumb: **Logic Apps to connect and orchestrate, Functions when you need real code.** A playbook can call a Function when one step needs it.

---

## 8. The answer, and three facts to remember

Back to the question: what should run an automatic response when Sentinel creates an incident?

**A Logic App, used as a Sentinel playbook. Answer B.**

- **A.** An Azure Function needs code and is not what Sentinel automation rules call directly.
- **C.** An analytics rule *detects* and creates the incident. It does not respond.
- **D.** A data collection rule shapes data on the way *in*. It never runs a response.

```mermaid
flowchart LR
    F1["1️⃣ Trigger = when<br/>one per workflow"] --- F2["2️⃣ Actions = what<br/>run in order, pass data forward"] --- F3["3️⃣ Playbook = a Logic App<br/>with a Sentinel trigger"]
```
*Three facts to remember from Episode 01.*

---

## 9. Quick practice (answers below)

**Q1.** How many triggers can one Logic App workflow have?

A. None · B. Exactly one · C. One per action · D. Unlimited

**Q2.** In `la-ingest-signins`, which action turns each CSV line into a JSON row?

A. `Lines` · B. `Non_empty_lines` · C. `Rows` · D. `Response`

**Q3.** True or false: to make a Sentinel playbook you need a different Azure service from the one that ingests the CSV.

<details>
<summary><b>Show answers</b></summary>

- **Q1: B.** One trigger starts the workflow; everything after it is an action.
- **Q2: C.** `Rows` is a *Select* action that maps each line to named columns.
- **Q3: False.** Both are Logic Apps. Only the trigger is different (HTTP request vs Sentinel incident).

</details>

---

## Try it yourself (5 minutes)

1. Open the Azure portal → **Logic apps** → `la-ingest-signins` (from [guide 02](../02-ingest-logic-app.md)).
2. Open the **designer** and find the trigger and the five actions from section 5.
3. Switch to **Code view** and match each block name to `workflow.json` in this repo.
4. Open **Run history**, pick the last run and click each step to see its input and output.

If you can point at the trigger, say what each action does and find one run in history, you have finished Episode 01.

---

## What's next

**Episode 02: Consumption vs Standard.** The two ways to host a Logic App, what each one costs, and why this lab uses Consumption. ▶ [youtu.be/p0GgjMBDTDg](https://youtu.be/p0GgjMBDTDg) · [Read the guide](02-consumption-vs-standard.md)

👉 Full series and every episode: [README → Logic Apps 101](../../README.md#part-2-soar-deep-dives-logic-apps-101--shuffle-101--thehive-101)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
