# Shuffle vs Cortex XSOAR: What Maps to What

> **Shuffle 101 · Episode 09** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> If your next job uses Cortex XSOAR, what you built here carries over. A side-by-side map of the ideas, and where the two really differ.

▶ **Watch:** [youtu.be/9c0ObkdcCuU](https://youtu.be/9c0ObkdcCuU) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`csv-to-thehive.md`](../csv-to-thehive.md) (has an XSOAR column)

> Learning lab. Conceptual comparison only, based on public documentation. Not affiliated with Palo Alto Networks or Shuffle.

```mermaid
flowchart TB
    subgraph Lab["This lab"]
        direction LR
        A1["Sentinel"] --> A2["Shuffle"] --> A3["TheHive"]
    end
    subgraph X["With Cortex XSOAR"]
        direction LR
        B1["SIEM"] --> B2["XSOAR<br/>orchestration + case + War Room"]
    end
    Lab ~~~ X
```
*In the lab, orchestration and case management are two tools. XSOAR puts them in one.*

---

## Start with a question

In XSOAR, an analyst runs commands and chats inside an incident, and every action is recorded in one timeline. What is that called, and what plays that role in this lab?

- **A.** Playground; Shuffle's app list
- **B.** War Room; the TheHive case (tasks, logs, timeline) plus Shuffle's run history
- **C.** Integration; the Sentinel connector
- **D.** Indicator; a TheHive observable

Hold your answer.

---

## 1. The everyday analogy: a phrasebook

Moving from Shuffle to XSOAR is like travelling with a phrasebook: the *ideas* are the same (where's the station, how much is this), only the *words* change. Learn the ideas once, then translate.

---

## 2. The map

| Idea | Shuffle + TheHive (this lab) | Cortex XSOAR |
|---|---|---|
| Connector to a tool | **App** | **Integration** (configured as an instance) |
| Stored credentials | **App authentication** | **Integration instance** settings / credentials |
| Automated procedure | **Workflow** | **Playbook** |
| Custom code step | Python node | **Script / automation** |
| Run on a timer | **Schedule trigger** | **Job** (time-triggered) |
| Started by an event | **Webhook trigger** | Fetch incidents from an integration |
| The thing being worked | Sentinel **incident** → TheHive **case** | **Incident** |
| Evidence values (IP, user, host) | TheHive **observables** | **Indicators** |
| Investigation timeline | TheHive case + Shuffle **runs** | **War Room** |
| Test a command alone | Run a single node | **Playground** |
| Small lookup storage | **Datastore / cache** | **Lists** |
| Data between steps | `$node.field` | **Context** data |
| Closing verdict | TheHive status (TruePositive…) → Sentinel classification | **Close reason** (False Positive, Resolved, Duplicate, Other by default) |

---

## 3. The same flow, two ways

```mermaid
flowchart TB
    subgraph L["Lab"]
        direction LR
        l1["Shuffle schedule<br/>lists New incidents"] --> l2["Create TheHive case<br/>+ observables"] --> l3["Analyst closes case"] --> l4["Shuffle closes<br/>Sentinel incident"]
    end
    subgraph XS["XSOAR"]
        direction LR
        x1["Integration fetches<br/>SIEM incidents"] --> x2["Playbook enriches,<br/>indicators extracted"] --> x3["Analyst works<br/>in War Room"] --> x4["Close reason,<br/>mirror to SIEM"]
    end
    L ~~~ XS
```
*Fetch → enrich → work → close and mirror. The steps survive the move.*

---

## 4. Where they really differ

| | Shuffle (+ TheHive) | Cortex XSOAR |
|---|---|---|
| Licence | Open source (backend AGPLv3, apps MIT) + TheHive Community licence | Commercial |
| Case management | Separate tool (TheHive) | Built in |
| Content | Community apps, OpenAPI-generated apps | Large marketplace of content packs |
| Hosting | You run the containers | Vendor-hosted or on-prem, per edition |
| Best for learning | See every API call yourself | See an enterprise SOC's daily tool |

---

## 5. What to say in an interview

```mermaid
flowchart LR
    I1["I built fetch,<br/>enrich, case, close"] --> I2["with de-duplication<br/>and etag-safe updates"] --> I3["and I know the<br/>XSOAR names for each"]
```
*Skills first, product names second.*

> "I built a SOAR loop from Sentinel to TheHive with Shuffle: scheduled fetch, case creation with observables, de-duplication, and closing the SIEM incident with the analyst's classification. In XSOAR terms: an integration fetching incidents, a playbook, indicators, the War Room, and mirroring the close reason."

---

## 6. The answer, and three facts to remember

**War Room; here, the TheHive case plus Shuffle's runs. Answer B.**

- **A.** The Playground is XSOAR's scratch area for testing commands outside any incident.
- **C** and **D** are real XSOAR terms, but for connectors and evidence values.

```mermaid
flowchart LR
    F1["1️⃣ App ≈ Integration<br/>Workflow ≈ Playbook"] --- F2["2️⃣ Observable ≈ Indicator<br/>Case work ≈ War Room"] --- F3["3️⃣ Same loop:<br/>fetch, enrich, work, close"]
```
*Three facts to remember from Episode 09.*

---

## 7. Quick practice (answers below)

**Q1.** What is the XSOAR word for a Shuffle app?

**Q2.** Which XSOAR feature matches Shuffle's schedule trigger?

**Q3.** Name XSOAR's four default close reasons.

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Integration.**
- **Q2:** A time-triggered **Job**.
- **Q3:** **False Positive, Resolved, Duplicate, Other.**

</details>

---

## Try it yourself (5 minutes)

Open [`csv-to-thehive.md`](../csv-to-thehive.md) and read the field-mapping table's XSOAR column. Pick three rows and say out loud how you'd do each one in XSOAR.

---

## What's next

You've finished **Shuffle 101**. 🎉 Next, the analyst's side: **TheHive 101, Episode 01: What Is TheHive?** ▶ [youtu.be/aeD8neImKjI](https://youtu.be/aeD8neImKjI) · [Read the guide](../thehive-101/01-what-is-thehive.md)

**Sources:** [Cortex XSOAR concepts](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSOAR/8/Cortex-XSOAR-Administrator-Guide/Concepts) · [War Room overview](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSOAR/8/Cortex-XSOAR-Administrator-Guide/War-Room-Overview) · [Customize incident close reasons](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSOAR/8.5/Cortex-XSOAR-On-prem-Documentation/Customize-incident-close-reasons) · [Shuffle on GitHub](https://github.com/Shuffle/Shuffle)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee, Palo Alto Networks or Microsoft. All data in this lab is synthetic.*
