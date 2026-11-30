# Shuffle Workflow Building Blocks: Triggers, Actions, Conditions

> **Shuffle 101 · Episode 05** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> The three pieces every Shuffle workflow is made of, how data passes between them, and how the lab's Workflow 1 uses each one.

▶ **Watch:** [youtu.be/NFdrzq62U2I](https://youtu.be/NFdrzq62U2I) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`soar/shuffle/sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py), guide [05](../05-shuffle-thehive.md) (section 5.3)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart LR
    T(["⚡ Trigger<br/>when"]) --> A["🧩 Action<br/>do one thing"] -->|"condition<br/>on the arrow"| B["🧩 Action"]
    A -->|"other condition"| C["🧩 Action"]
    classDef t fill:#fff4ce,stroke:#c19c00,color:#000;
    classDef a fill:#deecf9,stroke:#0078d4,color:#000;
    class T t;
    class A,B,C a;
```
*In Shuffle, conditions live on the arrows between actions.*

---

## Start with a question

Workflow 1 must check Sentinel for new incidents. Sentinel cannot call Shuffle. Which trigger do you use?

- **A.** Webhook
- **B.** Schedule
- **C.** User input
- **D.** Subflow

Hold your answer.

---

## 1. Triggers

| Trigger | Starts a run when… | Lab use |
|---|---|---|
| **Schedule** | A timer fires | Workflow 1: every 1 minute |
| **Webhook** | Something POSTs to the workflow's URL | Workflow 2: TheHive notification when a case closes |
| **User input** | A person approves or answers | Not used; good for "approve containment?" |
| **Subflow** | Another workflow calls this one | Not used; good for reusable steps |

---

## 2. The everyday analogy: a home automation routine

*"At 7:00 (**trigger**), if it's a weekday (**condition**), turn on the lights and start the coffee (**actions**)."* That's a Shuffle workflow.

---

## 3. Actions and passing data

Each action node is **an app + an action + its fields**. A field can use the output of earlier nodes:

| Reference | Means |
|---|---|
| `$exec` | The data the trigger started the run with (for example a webhook body) |
| `$node_name` | The result of the node with that name |
| `$node_name.field.subfield` | One value inside that result |
| `$node_name.#.field` | That field for **every** item of a list: the action runs once per item |

This is also why the lab's Python uses `chr(36)` for OData's `$filter`: Shuffle treats every `$word` as a reference.

---

## 4. Conditions

Click an arrow to add a **condition**, such as *`$check.seen` equals `false`*. If it is false, the next node is **skipped**. Two arrows from one node with opposite conditions give you if/else.

---

## 5. Workflow 1, block by block

The design in guide 05:

```mermaid
flowchart TB
    S(["⏰ Schedule: every 1 minute"]) --> T["Get Azure token"]
    T --> L["List incidents: status New"]
    L --> F["Keep incidents tagged auto-enriched"]
    F --> D{"Seen before?<br/>datastore key = incident name"}
    D -->|"yes"| X["Stop"]
    D -->|"no"| K["Store key"]
    K --> C["TheHive: create case + observables"]
    C --> W["Sentinel: comment 'Case #N opened',<br/>status Active"]
```
*Built from nodes: one trigger, HTTP actions, a condition and a datastore.*

The repo's version folds the middle into **one Python step** ([`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py)). It avoids duplicates more simply: after creating the case it sets the incident to **Active**, so the next "status New" query no longer returns it.

| Approach | Pros | Cons |
|---|---|---|
| Many nodes (guide diagram) | Every step visible in the run | More clicks to build |
| One Python step (repo) | Easy to read and version in Git | One node to debug; print good output |

---

## 6. The answer, and three facts to remember

**Schedule. Answer B.** Nothing pushes incidents to Shuffle, so it pulls them every minute.

```mermaid
flowchart LR
    F1["1️⃣ Schedule pulls,<br/>webhook is pushed"] --- F2["2️⃣ $node.field<br/>passes data"] --- F3["3️⃣ Conditions sit<br/>on arrows"]
```
*Three facts to remember from Episode 05.*

---

## 7. Quick practice (answers below)

**Q1.** What does `$exec` hold in a webhook-triggered run?

**Q2.** A node after a false condition shows as… ?

A. Failed · B. Skipped · C. Succeeded · D. Deleted

**Q3.** How does the repo's Python version avoid creating the same case twice?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** The body that was POSTed to the webhook.
- **Q2: B.** It didn't run, by design.
- **Q3:** It sets the Sentinel incident to **Active**, and it only lists incidents with status **New**.

</details>

---

## Try it yourself (10 minutes)

1. Create a workflow with a **Webhook** trigger and a *repeat back to me* node with the text `$exec`.
2. POST `{"hello":"lab"}` to the webhook URL with `curl` and open the run.
3. Add a condition on the arrow: `$exec.hello` equals `lab`. POST something else and watch the node get skipped.

---

## What's next

**Episode 06: Sentinel to TheHive.** Workflow 1, end to end. ▶ [youtu.be/ZhFhudBeHYw](https://youtu.be/ZhFhudBeHYw) · [Read the guide](06-sentinel-to-thehive.md)

**Sources:** [Shuffle workflows docs](https://shuffler.io/docs/workflows) · [Shuffle triggers docs](https://shuffler.io/docs/triggers)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
