# A Tour of Shuffle: Workflows, Apps & Runs

> **Shuffle 101 · Episode 03** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Find your way around the Shuffle UI: where workflows live, where apps come from, and where every run is recorded.

▶ **Watch:** [youtu.be/VYMlvE5P8Hg](https://youtu.be/VYMlvE5P8Hg) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`soar/shuffle/`](../../soar/shuffle/), guide [05](../05-shuffle-thehive.md)

> Learning lab. Synthetic data, lab tenant only. Menu names can move between Shuffle versions; the ideas stay the same.

```mermaid
flowchart TB
    subgraph UI["Shuffle UI"]
        direction LR
        W["🔀 Workflows<br/>build and edit"] ~~~ A["🧩 Apps<br/>connectors"] ~~~ R["📜 Runs<br/>what happened"] ~~~ AD["⚙️ Admin<br/>users, auth, environments"]
    end
```
*Four places you'll use in every episode.*

---

## Start with a question

Your Sentinel-to-TheHive workflow ran at 10:02, but no case appeared. Where in Shuffle do you go first?

- **A.** The Apps page
- **B.** The workflow's runs (executions), to open the 10:02 run
- **C.** Admin → Users
- **D.** Reinstall Shuffle

Hold your answer.

---

## 1. Workflows

A **workflow** is a canvas of nodes connected by arrows. The first node is the **trigger**; the rest are **actions**, each one an app doing one thing.

```mermaid
flowchart LR
    T(["⏰ Schedule<br/>trigger"]) --> P["🐍 Python step<br/>sentinel_to_thehive.py"] --> O(["Result:<br/>processed, cases"])
```
*This lab keeps each workflow small: one trigger, one Python step that holds the logic.*

In the editor you can: drag apps from the left, click a node to set its action and fields, add conditions on arrows, save, and **run** the workflow by hand to test it.

---

## 2. The everyday analogy: a recipe app

| Recipe app | Shuffle |
|---|---|
| Saved recipes | **Workflows** |
| Your kitchen gadgets | **Apps** |
| "Cooked on Tuesday, burnt the toast" | **Runs** |
| Household settings, who can edit | **Admin** |

---

## 3. Apps

An **app** is a connector packaged as a container, with a list of **actions** (for example *create case*, *GET*, *execute python*). You will meet three kinds:

| Kind | Example | Used here for |
|---|---|---|
| Tool apps | TheHive, many SIEM and EDR apps | Optional: native TheHive actions |
| Generic apps | HTTP, Shuffle Tools (Python, repeat back) | Calling Sentinel and TheHive REST APIs |
| Your own apps | Built from an OpenAPI spec | Any API Shuffle doesn't ship |

Apps that need credentials read them from **App authentication** (Episode 04), not from the workflow fields.

---

## 4. Runs

Every time a workflow starts, Shuffle records a **run** (execution): when it started, its status, and every node's result.

```mermaid
flowchart TB
    R["Run 10:02"] --> N1["Schedule ✅"]
    N1 --> N2["Python ✅<br/>output: processed 0"]
    N2 --> Q{"processed 0?"}
    Q -->|"yes"| W["No New incidents,<br/>or none matched"]
```
*A green run can still tell you nothing happened. Read the output, not just the colour.*

---

## 5. Admin

| Area | Why you care in this lab |
|---|---|
| **Users** | One admin, created on first visit (Episode 02) |
| **App authentication** | Where the Azure client secret and TheHive API key live |
| **Environments** | Where runs execute (the default on-prem environment with Orborus) |
| **Datastore / cache** | Key-value storage a workflow can use, for example to remember incidents it already handled |

---

## 6. The answer, and three facts to remember

**The workflow's runs. Answer B.** Open the 10:02 run and read the Python step's output.

```mermaid
flowchart LR
    F1["1️⃣ Workflow =<br/>trigger + actions"] --- F2["2️⃣ App =<br/>container with actions"] --- F3["3️⃣ Run =<br/>the evidence"]
```
*Three facts to remember from Episode 03.*

---

## 7. Quick practice (answers below)

**Q1.** Where should a TheHive API key be stored?

A. In a workflow field · B. In App authentication · C. In the repo's `.http` file · D. In the workflow name

**Q2.** A run is green but the output says `{"processed": 0, "cases": []}`. Is something broken?

**Q3.** Name two kinds of trigger a workflow can start from.

<details>
<summary><b>Show answers</b></summary>

- **Q1: B.** Never in fields that are saved and exported with the workflow.
- **Q2:** Not necessarily. There may be no **New** incidents, or they were already handled and set to Active.
- **Q3:** Any two of: schedule, webhook, user input, subflow.

</details>

---

## Try it yourself (10 minutes)

1. Log in, open **Workflows** → **Create** a workflow called `hello-lab`.
2. Add a **Shuffle Tools** node, action *repeat back to me*, text `learning lab`. Run it.
3. Open the run and find your text in the node's result.

---

## What's next

**Episode 04: Apps & Authentication.** Keep secrets out of workflows. ▶ [youtu.be/9jWX_MorsbU](https://youtu.be/9jWX_MorsbU) · [Read the guide](04-apps-and-authentication.md)

**Sources:** [Shuffle documentation](https://shuffler.io/docs) · [Shuffle workflows docs](https://shuffler.io/docs/workflows)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
