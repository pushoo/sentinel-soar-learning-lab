# Logic App Triggers: HTTP Request, Schedule & Events

> **Logic Apps 101 · Episode 03** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Every run starts with exactly one trigger. Here are the three kinds you will use, and the two this lab depends on.

▶ **Watch:** [youtu.be/4r1blb4qmwE](https://youtu.be/4r1blb4qmwE) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`logic-apps/ingest-signins/workflow.json`](../../logic-apps/ingest-signins/workflow.json), [`playbooks/la-pb-ip-enrich/workflow.json`](../../playbooks/la-pb-ip-enrich/workflow.json)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    H["🌐 Request (HTTP)<br/>someone calls a URL"] --> W(("Workflow<br/>run"))
    S["⏰ Recurrence<br/>a timer goes off"] --> W
    E["📣 Event / connector<br/>a service says something happened"] --> W
    classDef t fill:#fff4ce,stroke:#c19c00,color:#000;
    class H,S,E t;
```
*Three doors into the same room: push, timer, or event.*

---

## Start with a question

Your ingest Logic App must accept a CSV that you send from your laptop with `curl`, and answer straight away with how many rows it sent. Which trigger do you choose?

- **A.** Recurrence, every minute
- **B.** When a HTTP request is received (Request)
- **C.** Microsoft Sentinel incident
- **D.** When a blob is added or modified

Hold your answer.

---

## 1. One trigger, then actions

A workflow has **exactly one trigger**. It is the first card in the designer and the first block in code view. Nothing runs until it fires, and every run in history starts with it.

| Trigger kind | Who starts the run | Typical use |
|---|---|---|
| **Request (HTTP)** | A caller sends an HTTP request to the workflow's URL | Push data in, webhooks, testing with `curl` |
| **Recurrence** | Azure, on a schedule | Polling an API, nightly reports |
| **Event / connector** | Another service (webhook or polling connector) | Sentinel incident created, blob added, email arrived |

---

## 2. The everyday analogy: three ways a café starts an order

| In the café | In a Logic App |
|---|---|
| A customer walks up and orders | **Request**: someone calls the URL |
| The baker starts bread at 6:00 every morning | **Recurrence**: the timer fires |
| The delivery app pings: "new order!" | **Event**: a connector tells the workflow |

---

## 3. Request trigger: the lab's ingest door

```mermaid
sequenceDiagram
    autonumber
    participant You as You (curl)
    participant LA as la-ingest-signins
    participant API as Logs Ingestion API
    You->>LA: POST signins.csv to the trigger URL
    LA->>LA: Lines, Non_empty_lines, Rows
    LA->>API: POST rows (managed identity)
    API-->>LA: 204
    LA-->>You: 202 + rowsSent and table
```
*The caller waits for the Response action, so you see the result in your terminal.*

In `workflow.json` it is only a few lines:

```json
"triggers": {
  "When_a_CSV_is_posted": {
    "type": "Request",
    "kind": "Http",
    "inputs": { "method": "POST" }
  }
}
```

Things to remember:

- The **URL is generated when you save** the workflow. Copy it from **Overview → Workflow URL** or from the trigger card.
- **Treat that URL like a password.** It carries a signature (`sig=…`) that lets anyone who has it start a run.
- Pair it with a **Response** action if the caller should get an answer. This lab returns `202` and `{"rowsSent":58,"table":"SignInDemo_CL"}`.

Test it:

```bash
curl -sS -X POST -H "Content-Type: text/plain" --data-binary @signins.csv "$SIGNINS_TRIGGER_URL"
```

---

## 4. Recurrence: when a timer is the right answer

A Recurrence trigger runs on a frequency (minute, hour, day, week, month) with an optional time zone and start time. It is the right choice when **you have to go and ask** for data, because the other system cannot push it.

```mermaid
flowchart LR
    R["⏰ Every 15 minutes"] --> G["HTTP GET<br/>new items since last run"] --> C{"Anything new?"}
    C -->|yes| D["Process"]
    C -->|no| X["End: cheap run"]
```
*Polling pattern. On Consumption, every run is billed, even the empty ones.*

This lab does not need one for Logic Apps, but you will meet the same idea in Shuffle: Workflow 1 polls Sentinel **every minute** for new incidents ([Shuffle 101](../shuffle-101/README.md)).

---

## 5. Event triggers: the playbook's door

The playbook `la-pb-ip-enrich` starts with the **Microsoft Sentinel incident** trigger. Under the hood it is a webhook: when you save, the Logic App registers a callback URL with the connector, and the connector calls it when an automation rule runs the playbook.

```mermaid
flowchart TB
    I{{"Sentinel incident created"}} --> AR["Automation rule<br/>'Run playbook'"]
    AR --> T(["Microsoft Sentinel incident trigger"])
    T --> A["Actions: watchlist, entities, update incident"]
```
*Sentinel pushes the whole incident (entities included) into the trigger output.*

Other event triggers work the same way. The guide's alternative ingest uses **Azure Blob Storage → When a blob is added or modified (properties only) (V2)**, so dropping a CSV into storage starts the run.

---

## 6. Trigger settings worth knowing

| Setting | What it does |
|---|---|
| **Trigger conditions** | An expression that must be true, or the run never starts (and is not billed as a full run) |
| **Concurrency control** | Limit how many runs execute at the same time |
| **Secure inputs/outputs** | Hide the trigger's data in run history |
| **Split on** | One run per array item instead of one run for the whole array |

---

## 7. The answer, and three facts to remember

**Request (HTTP). Answer B.** You push the CSV, and the caller gets the Response back.

- **A** would poll, but there is nothing to poll: the CSV is on your laptop.
- **C** starts from Sentinel incidents, not from files you send.
- **D** works only if you upload to Blob Storage first, and it cannot reply to `curl`.

```mermaid
flowchart LR
    F1["1️⃣ One trigger<br/>per workflow"] --- F2["2️⃣ Push = Request<br/>Pull = Recurrence"] --- F3["3️⃣ Playbooks use the<br/>Sentinel trigger"]
```
*Three facts to remember from Episode 03.*

---

## 8. Quick practice (answers below)

**Q1.** Where do you find the URL of a Request trigger?

A. Only in Azure CLI output · B. Overview → Workflow URL, or on the trigger card after saving · C. In the Logic App's managed identity · D. It is always the same URL

**Q2.** Why should the trigger URL never appear in a screenshot or a repo?

**Q3.** Which trigger does Shuffle's Sentinel-to-TheHive workflow use, and why?

<details>
<summary><b>Show answers</b></summary>

- **Q1: B.** The URL exists only after the first save.
- **Q2:** It contains a signature. Anyone with the full URL can start runs.
- **Q3:** A **schedule** (every 1 minute). It pulls New incidents from the Sentinel API, because nothing pushes them to Shuffle.

</details>

---

## Try it yourself (5 minutes)

1. Open `la-ingest-signins` → **Logic app designer** → click the trigger card. Copy the URL (and keep it private).
2. Run the `curl` command above. Expect `{"rowsSent":58,"table":"SignInDemo_CL"}`.
3. Open `la-pb-ip-enrich` and compare: same designer, different first card.

---

## What's next

**Episode 04: Actions in the Designer.** Compose, Filter array, Select and HTTP, step by step. ▶ [youtu.be/KMZSv3dlmFU](https://youtu.be/KMZSv3dlmFU) · [Read the guide](04-actions-in-the-designer.md)

**Sources:** [Schedules and Recurrence trigger](https://learn.microsoft.com/azure/logic-apps/concepts-schedule-automated-recurring-tasks-workflows) · [Request trigger](https://learn.microsoft.com/azure/connectors/connectors-native-reqres)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
