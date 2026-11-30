# TheHive Alerts vs Cases: What's the Difference?

> **TheHive 101 · Episode 03** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> An alert is a signal to look at. A case is an investigation. Learn how one becomes the other, and why this lab skips straight to cases.

▶ **Watch:** [youtu.be/y5EJ-JRB7Hc](https://youtu.be/y5EJ-JRB7Hc) · **Series:** [TheHive 101](README.md) · **Lab files:** [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py), [`thehive.http`](../../soar/api/thehive.http)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart TB
    SRC["Source<br/>SIEM, email, EDR"] --> AL["🔔 Alert<br/>New"]
    AL -->|"worth investigating"| NC["📁 New case"]
    AL -->|"same incident as an open case"| MG["📁 Merge into existing case"]
    AL -->|"noise, duplicate"| CL["✖ Close / ignore alert"]
```
*Every alert ends one of three ways.*

---

## Start with a question

Two hundred phishing reports arrive about the **same** email campaign. You want to investigate it **once**. What do you do in TheHive?

- **A.** Open 200 cases
- **B.** Create one case and merge the related alerts into it
- **C.** Delete the alerts
- **D.** Turn each report into a task

Hold your answer.

---

## 1. The difference

| | **Alert** | **Case** |
|---|---|---|
| Is | A notification from a source | An investigation |
| Created by | Usually a tool through the API | A person, a template, or a tool promoting an alert |
| Has | Title, severity, source, observables | All that, plus **tasks**, **TTPs**, assignee, timeline, closing verdict |
| Ends by | Becoming a case, being merged, or being closed | Being closed with a status and summary |
| Volume | Many | Few |

---

## 2. The everyday analogy: a doorbell camera

The camera pings you every time something moves (**alerts**): the cat, a delivery, the wind. Most you dismiss. When someone tries the door handle three nights in a row, you **open a file** (**case**) and attach all three clips (**merge**).

---

## 3. Alert identity: no duplicates

An alert is identified by **type + source + sourceRef** within an organisation. A tool sending the same three values twice can't create a second alert. That makes alerts a safe landing zone for noisy feeds.

```mermaid
flowchart LR
    A1["type: sentinel<br/>source: law-soc-lab<br/>sourceRef: sentinel-7"] --> Q{"Already exists?"}
    Q -->|"yes"| R["Rejected as duplicate"]
    Q -->|"no"| N["New alert"]
```

---

## 4. Why this lab creates cases directly

```mermaid
flowchart TB
    subgraph Lab["This lab"]
        direction LR
        I["Sentinel incident<br/>already correlated + enriched"] --> C["TheHive case"]
    end
    subgraph Alt["Alternative design"]
        direction LR
        I2["Sentinel incident"] --> A2["TheHive alert"] --> C2["Analyst promotes<br/>to case"]
    end
    Lab ~~~ Alt
```
*Triage already happened in Sentinel, so the lab skips the alert step.*

By the time Shuffle sees an incident, Sentinel has **correlated** it (the analytics rule), and the playbook has **enriched** it and tagged it `auto-enriched`. It is already worth investigating, so `sentinel_to_thehive.py` posts straight to `/api/v1/case`. Duplicates are prevented on the Sentinel side instead (status New → Active).

Choose alerts instead when the source is noisy, unfiltered, or when you want an analyst to decide what becomes a case.

| Use alerts when… | Use cases directly when… |
|---|---|
| The feed is raw and noisy | The SIEM has already triaged it |
| Many signals describe one event | One incident = one investigation |
| A person should decide | The decision is already made by a rule |

---

## 5. The answer, and three facts to remember

**One case, with the related alerts merged in. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Alert = signal<br/>Case = investigation"] --- F2["2️⃣ Alerts: promote,<br/>merge or close"] --- F3["3️⃣ type + source + sourceRef<br/>blocks duplicates"]
```
*Three facts to remember from Episode 03.*

---

## 6. Quick practice (answers below)

**Q1.** What three fields identify an alert?

**Q2.** Name one thing a case has that an alert doesn't.

**Q3.** How does this lab prevent duplicate cases without using alerts?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **type**, **source** and **sourceRef**.
- **Q2:** Any of: tasks, TTPs, assignee workflow, closing status and summary.
- **Q3:** Shuffle sets the Sentinel incident to **Active** after creating the case, and only fetches **New** incidents.

</details>

---

## Try it yourself (10 minutes)

1. Using [`thehive.http`](../../soar/api/thehive.http) as a model, POST an **alert** to `/api/v1/alert` with type `lab`, source `manual`, sourceRef `test-1`.
2. POST the same alert again and read the error.
3. In the UI, promote the first alert to a case. Then delete both test records.

---

## What's next

**Episode 04: Anatomy of a Case.** Observables, tasks, TTPs and timeline. ▶ [youtu.be/bgHh1iAGdqw](https://youtu.be/bgHh1iAGdqw) · [Read the guide](04-anatomy-of-a-case.md)

**Sources:** [TheHive alerts](https://docs.strangebee.com/thehive/user-guides/analyst-corner/alerts/about-alerts/) · [Close an alert](https://docs.strangebee.com/thehive/user-guides/analyst-corner/alerts/close-an-alert/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
