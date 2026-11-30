# Logic App Run History: Debug & Resubmit a Run

> **Logic Apps 101 · Episode 07** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Every run is recorded, step by step, with its inputs and outputs. Learn to read it, find the broken step, and run it again.

▶ **Watch:** [youtu.be/A1IUFiYpXes](https://youtu.be/A1IUFiYpXes) · **Series:** [Logic Apps 101](README.md) · **Lab files:** guide [02](../02-ingest-logic-app.md) (Troubleshooting), [`docs/csv-to-thehive.md`](../csv-to-thehive.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    T["✅ Trigger"] --> L["✅ Lines"] --> N["✅ Non_empty_lines"] --> R["✅ Rows"] --> H["❌ Send_to_Logs_Ingestion_API<br/>403"] --> RE["⏭️ Response<br/>skipped"]
    classDef ok fill:#dff6dd,stroke:#107c10,color:#000;
    classDef bad fill:#fde7e9,stroke:#a4262c,color:#000;
    classDef skip fill:#f3f2f1,stroke:#8a8886,color:#000;
    class T,L,N,R ok;
    class H bad;
    class RE skip;
```
*A failed run reads like a traffic light: find the first red step.*

---

## Start with a question

A run of `la-ingest-signins` failed. Every step up to `Rows` is green, `Send_to_Logs_Ingestion_API` is red with `400`, and `Response` is grey. Where should you look first?

- **A.** The trigger's inputs
- **B.** The `Response` action
- **C.** The HTTP step's output body, then the column names and types that `Rows` produced
- **D.** The Logic App's pricing plan

Hold your answer.

---

## 1. Two histories

| History | Shows | Where |
|---|---|---|
| **Trigger history** | Every time the trigger was checked or fired, and whether a run started | Overview → **Trigger history** |
| **Run history** | Every run, its status, duration, and each step's inputs and outputs | Overview → **Runs history** |

A Request trigger that is never called leaves both empty. If your `curl` returned an error and there is **no run**, the request never reached the workflow: check the URL.

---

## 2. The everyday analogy: a parcel tracking page

A tracking page lists every stop: *picked up, sorted, out for delivery, failed: address not found*. You don't phone every depot; you look for the **first stop that went wrong**. Run history is the tracking page for your data.

---

## 3. Reading one run

```mermaid
flowchart TB
    O["Open the run"] --> S["Find the first<br/>red step"]
    S --> I["Read its INPUTS<br/>what it was given"]
    S --> P["Read its OUTPUTS<br/>status code + body"]
    I --> Q{"Bad input?"}
    Q -->|yes| B["Go back one step:<br/>what produced it?"]
    Q -->|no| C["The step itself:<br/>auth, URL, permission"]
```
*Inputs tell you what it got. Outputs tell you what it said back.*

Step statuses you will see:

| Status | Meaning |
|---|---|
| **Succeeded** | Done |
| **Failed** | Error; the details are in the outputs |
| **Skipped** | Did not run, because the step before did not finish as its `runAfter` expected |
| **Running / Waiting** | Still in progress |
| **Cancelled** | Stopped by a person or a limit |

---

## 4. The lab's common failures, by step

| Red step | Output | Likely cause (from guide 02) |
|---|---|---|
| `Send_to_Logs_Ingestion_API` | `403` | Role assignment missing or not applied yet; wrong audience |
| `Send_to_Logs_Ingestion_API` | `400` | Column names or types don't match the table |
| *(green)* but no rows in Sentinel | `204` | Wait a few minutes; the DCR transform may have filtered everything |
| `Rows` succeeded, columns shifted | n/a | A field contained a comma; the parser is deliberately simple |

---

## 5. Resubmit vs run again

```mermaid
flowchart TB
    F["Failed run"] --> FIX["Fix the cause<br/>role, mapping, URL"]
    FIX --> RS["Resubmit<br/>same trigger data, new run"]
    FIX --> RW["Run with payload<br/>new data you paste"]
    RS --> N["New run in history,<br/>linked to the original"]
    RW --> N
```
*Resubmit replays the original trigger input, so you don't have to send the CSV again.*

- **Resubmit** (from the run's toolbar): starts a new run with the **same trigger inputs**. Perfect after you fix a permission.
- **Run → Run with payload** (designer): start a run with a body you paste. The lab guide notes the portal sends it as JSON, so paste the CSV as one JSON string with `\n` for line breaks.

> Resubmitting sends the same rows again. For an ingest workflow that means duplicate rows in the table, so only resubmit runs that failed **before** the data was sent.

---

## 6. Keep secrets out of history

Run history stores inputs and outputs. Anything you type into an action can end up there. For any action that handles a secret (for example the AbuseIPDB key in the playbook), open **Settings** and turn on **Secure inputs** and **Secure outputs**. History then shows that the value was hidden, not the value.

---

## 7. The answer, and three facts to remember

**The HTTP step's output, then what `Rows` produced. Answer C.** `400` means the API understood the call but rejected the data.

- **A.** The trigger worked: the steps after it ran.
- **B.** `Response` was skipped because the step before it failed.
- **D.** Pricing doesn't cause a `400`.

```mermaid
flowchart LR
    F1["1️⃣ First red step<br/>is the clue"] --- F2["2️⃣ Inputs vs outputs<br/>tell you which side broke"] --- F3["3️⃣ Fix, then Resubmit<br/>with the same data"]
```
*Three facts to remember from Episode 07.*

---

## 8. Quick practice (answers below)

**Q1.** `curl` returns an error, and there is no new entry in run history. What is wrong?

**Q2.** Why is `Response` "Skipped" when the HTTP step fails?

**Q3.** When would resubmitting an ingest run be a bad idea?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** The request never reached the workflow: wrong or expired trigger URL, wrong method, or a network issue.
- **Q2:** Its `runAfter` says "run after Send_to_Logs_Ingestion_API **Succeeded**". That didn't happen.
- **Q3:** When the data was already sent. You would ingest the same rows twice.

</details>

---

## Try it yourself (5 minutes)

1. Break it on purpose: in **Parameters**, add a typo to `ingestionUrl`. Post the CSV.
2. Open the failed run. Find the red step, read the inputs (the bad URL) and the output.
3. Fix the parameter, then **Resubmit** the failed run. Confirm `SignInDemo_CL | count` went up by 58, not 116.

---

## What's next

**Episode 08: Logic Apps as Microsoft Sentinel Playbooks.** The same skills, now responding to incidents. ▶ [youtu.be/6OSUxf4hVsM](https://youtu.be/6OSUxf4hVsM) · [Read the guide](08-logic-apps-as-sentinel-playbooks.md)

**Sources:** [Monitor workflow run status and review history](https://learn.microsoft.com/azure/logic-apps/monitor-logic-apps) · [Secure data in run history](https://learn.microsoft.com/azure/logic-apps/logic-apps-securing-a-logic-app)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
