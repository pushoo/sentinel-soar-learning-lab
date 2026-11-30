# TheHive Timelines & Dashboards

> **TheHive 101 · Episode 07** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Zoom in with the case timeline to tell one incident's story. Zoom out with dashboards to see what your SOC is dealing with.

▶ **Watch:** [youtu.be/ocHoAvH_dcw](https://youtu.be/ocHoAvH_dcw) · **Series:** [TheHive 101](README.md) · **Lab files:** [`use-cases/`](../use-cases/), guide [06](../06-dry-run-and-cleanup.md)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart LR
    subgraph Z1["🔍 Zoom in"]
        TL["Case timeline<br/>one incident, in order"]
    end
    subgraph Z2["🔭 Zoom out"]
        DB["Dashboards<br/>all cases, trends"]
    end
    Z1 ~~~ Z2
```
*Timeline answers "what happened here?". Dashboards answer "what's happening to us?".*

---

## Start with a question

Your manager asks: *"How many PII cases did we close last month, and how many were High or Critical?"* Where do you get the answer in TheHive?

- **A.** Open every case and count
- **B.** A dashboard widget that counts closed cases tagged for PII, grouped by severity
- **C.** The case timeline
- **D.** Shuffle's run history

Hold your answer.

---

## 1. The everyday analogy: a diary and a fitness app

A **diary** tells you what happened on one day, in order. A **fitness app** shows you weeks of runs as charts. You need both: the diary to explain one bad day, the charts to see you're getting slower.

---

## 2. The case timeline

The timeline puts a case's events in order: when it was created, when tasks started and finished, when observables were added, and the dates you attach to TTPs. For the brute-force case it reads like this:

```mermaid
timeline
    title Brute-force case, learning lab
    Attack : 37 failed sign-ins from 185.220.101.45 : 1 success for lab.victim
    Detect : Sentinel incident created : Playbook raises it to High
    Orchestrate : Shuffle creates TheHive case : Observables added
    Respond : Analyst takes the case : Sessions revoked, password reset
    Close : True Positive with summary : Sentinel incident closed by Shuffle
```
*From first failed login to closed incident: the story you tell in a post-incident review.*

Use it to:

- Write the **closing summary** (Episode 06).
- Measure **time to respond**: case created → In progress → closed.
- Spot gaps: a long wait between "case created" and "In progress" means the queue is too long.

---

## 3. Dashboards

A **dashboard** is a page of **widgets**, each a query over cases, alerts, tasks or observables, drawn as a counter, bar, donut, line chart or table.

```mermaid
flowchart TB
    subgraph D["📊 SOC-Lab dashboard"]
        direction LR
        W1["Counter<br/>open cases"] ~~~ W2["Donut<br/>cases by severity"] ~~~ W3["Bar<br/>closed by status"]
        W4["Line<br/>cases per day"] ~~~ W5["Table<br/>top IOC observables"] ~~~ W6["Bar<br/>cases by tag"]
    end
```
*Six widgets that answer the questions a SOC lead asks every week.*

Good first widgets for this lab:

| Widget | Query idea | Answers |
|---|---|---|
| Open cases | Cases, stage not Closed | "What's in the queue?" |
| By severity | Cases, group by severity | "How bad is it?" |
| Closed by status | Closed cases, group by status | "How many were real?" |
| By tag | Cases, group by tag (`sentinel`, `PII Exposure`…) | "Which use case is busiest?" |
| Top IOCs | Observables with IOC = true, by value | "Which IP keeps coming back?" |

Dashboards can be private or shared with your organisation.

---

## 4. Use case 2 makes a great dashboard

The PII use case creates **six cases with four severities** from one CSV ([use case 2](../use-cases/02-pii-exposure.md)). Build the "by severity" donut after running it and compare it with the list `make_pii_findings.py` printed: they should match.

---

## 5. The answer, and three facts to remember

**A dashboard widget. Answer B.**

- **A** works, but it doesn't scale and it's easy to miscount.
- **C** covers one case.
- **D** shows automation runs, not case outcomes.

```mermaid
flowchart LR
    F1["1️⃣ Timeline =<br/>one case's story"] --- F2["2️⃣ Dashboard =<br/>widgets over many cases"] --- F3["3️⃣ Created → In progress<br/>= time to respond"]
```
*Three facts to remember from Episode 07.*

---

## 6. Quick practice (answers below)

**Q1.** Which widget type would you use for "how many cases are open right now"?

**Q2.** How can the timeline show that the queue is too long?

**Q3.** What should the PII severity donut match after you run use case 2?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** A **counter**.
- **Q2:** A long gap between "case created" and "In progress".
- **Q3:** The expected severities that `make_pii_findings.py` printed.

</details>

---

## Try it yourself (15 minutes)

1. Open the closed brute-force case and read its timeline top to bottom.
2. Create a dashboard **SOC-Lab overview** with an open-cases counter and a by-severity donut.
3. Run use case 2, then check the donut against the generator's printed list.

---

## What's next

**Episode 08: TheHive vs Cortex XSOAR War Room.** How the analyst's workspace compares. ▶ [youtu.be/tmMaiMG_7tM](https://youtu.be/tmMaiMG_7tM) · [Read the guide](08-thehive-vs-xsoar-war-room.md)

**Sources:** [TheHive documentation](https://docs.strangebee.com/thehive/) · [Mermaid timeline syntax](https://mermaid.js.org/syntax/timeline.html)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Palo Alto Networks, Shuffle or Microsoft. All data in this lab is synthetic.*
