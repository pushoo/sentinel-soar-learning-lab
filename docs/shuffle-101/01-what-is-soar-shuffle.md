# What Is SOAR? Shuffle Open-Source SOAR Explained

> **Shuffle 101 · Episode 01** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> What SOAR means, why a SOC needs it, and where Shuffle sits between Microsoft Sentinel and TheHive in this lab.

▶ **Watch:** [youtu.be/1i_kBLCBN74](https://youtu.be/1i_kBLCBN74) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`soar/shuffle/`](../../soar/shuffle/), guide [05](../05-shuffle-thehive.md)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart LR
    S["🛡️ Sentinel<br/>detects"] --> SH["🔀 Shuffle<br/>orchestrates"] --> H["🐝 TheHive<br/>analyst works the case"]
    H -.->|"case closed"| SH -.->|"incident closed"| S
    classDef soar fill:#fff4ce,stroke:#c19c00,color:#000;
    class SH soar;
```
*Shuffle is the glue: it moves the incident out, and brings the verdict back.*

---

## Start with a question

A SOC has a SIEM that creates incidents and a case-management tool where analysts work. Today an analyst copies every incident by hand into the case tool, then copies the verdict back. Which kind of tool removes that copy-paste?

- **A.** Another SIEM
- **B.** A SOAR platform
- **C.** An EDR agent
- **D.** A threat-intel feed

Hold your answer.

---

## 1. SOAR in three words

| Letter | Means | In this lab |
|---|---|---|
| **S**ecurity **O**rchestration | Connect tools so data moves between them | Sentinel incident → TheHive case |
| **A**utomation | Do repeatable steps without a person | Create case, add observables, comment, set status |
| **R**esponse | Act on the outcome | Close the Sentinel incident with the analyst's verdict |

---

## 2. The everyday analogy: a restaurant expediter

In a busy kitchen, the **expediter** stands between the dining room and the cooks. Tickets come in, the expediter routes them to the right station, and when a plate is ready, sends it back out. The expediter doesn't cook. **Shuffle doesn't detect and doesn't investigate.** It routes.

```mermaid
flowchart TB
    subgraph Kitchen["🍽️ Restaurant"]
        direction LR
        W["Waiter takes order"] --> E["Expediter routes ticket"] --> C["Cook prepares"] --> E2["Expediter sends plate out"]
    end
    subgraph SOC["🔐 This lab"]
        direction LR
        S["Sentinel creates incident"] --> SH["Shuffle routes it"] --> T["Analyst works TheHive case"] --> SH2["Shuffle sends verdict back"]
    end
    Kitchen ~~~ SOC
```

---

## 3. What Shuffle is

**Shuffle** is an open-source SOAR platform. Its backend is AGPLv3, and its apps, app SDK and workflows are MIT. It runs as Docker containers on your own machine or VM.

| Concept | One line |
|---|---|
| **Workflow** | A graph of steps, started by a trigger |
| **App** | A connector to a tool (TheHive, HTTP, Python…), each a container with actions |
| **Trigger** | Schedule, webhook, user input or subflow |
| **Run (execution)** | One pass through a workflow, with every step's result saved |

---

## 4. Shuffle's two jobs in this lab

```mermaid
flowchart TB
    subgraph W1["Workflow 1 · Sentinel → TheHive"]
        direction LR
        A1["⏰ Every minute"] --> A2["List New incidents"] --> A3["Create case + observables"] --> A4["Comment, set Active"]
    end
    subgraph W2["Workflow 2 · TheHive closed → Sentinel"]
        direction LR
        B1["Webhook or poll"] --> B2["Find closed cases"] --> B3["Close the incident<br/>with classification"] --> B4["Tag sentinel-closed"]
    end
    W1 ~~~ W2
```
*Code: [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py) and [`thehive_closed_to_sentinel.py`](../../soar/shuffle/thehive_closed_to_sentinel.py).*

---

## 5. Why not just more Logic Apps?

You *could* do it all with Logic Apps playbooks. This lab uses Shuffle to learn the pattern most SOCs meet: **a vendor-neutral SOAR in the middle**.

| | Sentinel playbook (Logic App) | Shuffle |
|---|---|---|
| Lives in | Azure | Your Docker host |
| Best at | Quick enrichment inside Sentinel | Moving work between tools |
| Started by | An automation rule | Its own schedule or webhook |
| Cost model | Per execution | Free software; you pay for the host |

In the lab they work together: the playbook enriches and tags `auto-enriched`, then Shuffle takes over.

---

## 6. The answer, and three facts to remember

**A SOAR platform. Answer B.**

- **A.** A second SIEM detects more; it doesn't move work.
- **C.** EDR protects endpoints.
- **D.** A feed adds context; it doesn't route cases.

```mermaid
flowchart LR
    F1["1️⃣ SOAR = orchestrate,<br/>automate, respond"] --- F2["2️⃣ Shuffle routes,<br/>it doesn't detect"] --- F3["3️⃣ Two workflows:<br/>out and back"]
```
*Three facts to remember from Episode 01.*

---

## 7. Quick practice (answers below)

**Q1.** In this lab, which tool decides whether an incident is a true positive?

A. Sentinel · B. Shuffle · C. The analyst, in TheHive · D. The Logic App

**Q2.** What does Workflow 2 send back to Sentinel?

**Q3.** True or false: Shuffle needs Microsoft Sentinel to run.

<details>
<summary><b>Show answers</b></summary>

- **Q1: C.** People decide; Shuffle only carries the decision back.
- **Q2:** Status **Closed**, a **classification** (for example TruePositive) and a comment with the TheHive case number.
- **Q3:** False. Shuffle is vendor-neutral; Sentinel is just one of its apps here.

</details>

---

## Try it yourself (5 minutes)

1. Open [`docs/csv-to-thehive.md`](../csv-to-thehive.md) and find the hops that Shuffle owns.
2. Open [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py) and find the four numbered comments. Match each to section 4.

---

## What's next

**Episode 02: Where Shuffle Runs.** Docker, ports, and locking it down. ▶ [youtu.be/oA4Yeb_RwYk](https://youtu.be/oA4Yeb_RwYk) · [Read the guide](02-where-shuffle-runs.md)

**Sources:** [Shuffle on GitHub](https://github.com/Shuffle/Shuffle) · [Shuffle documentation](https://shuffler.io/docs)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
