# TheHive vs Cortex XSOAR War Room

> **TheHive 101 · Episode 08** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Compare the analyst's workspace in TheHive with the War Room in Cortex XSOAR, so the skills you built here transfer to your next SOC.

▶ **Watch:** [youtu.be/tmMaiMG_7tM](https://youtu.be/tmMaiMG_7tM) · **Series:** [TheHive 101](README.md) · **Lab files:** [`csv-to-thehive.md`](../csv-to-thehive.md) (XSOAR column), [Shuffle 101 Episode 09](../shuffle-101/09-shuffle-vs-xsoar.md)

> Learning lab. Conceptual comparison only, based on public documentation.

```mermaid
flowchart TB
    subgraph TH["🐝 TheHive case"]
        direction LR
        a1["Details"] ~~~ a2["Tasks + logs"] ~~~ a3["Observables"] ~~~ a4["TTPs"] ~~~ a5["Timeline"]
    end
    subgraph WR["⚔️ XSOAR incident"]
        direction LR
        b1["Summary / layout"] ~~~ b2["Work plan<br/>playbook tasks"] ~~~ b3["Indicators"] ~~~ b4["War Room<br/>chat, commands, notes, evidence"]
    end
    TH ~~~ WR
```
*Same job, different layout: TheHive spreads it across tabs, XSOAR centres it on the War Room.*

---

## Start with a question

In XSOAR, an analyst types a command in the War Room to look up an IP, and the result is saved in the incident. Where would you record the same check in this lab?

- **A.** Nowhere; TheHive can't record it
- **B.** In the task log of the relevant task, with the IP as an observable
- **C.** In Shuffle's settings
- **D.** In the Sentinel workbook

Hold your answer.

---

## 1. What the War Room is

In Cortex XSOAR, **every incident has its own War Room**: a running audit trail of everything that happened in it, by people and by automation. Analysts chat, add notes, mark entries as evidence, and run integration commands from a CLI, and the results land in the same stream. A separate **Playground** is for testing commands outside any incident.

---

## 2. The everyday analogy: a group chat vs a binder

The **War Room** is a group chat where the robots post too: everything is one stream, newest at the bottom. A **TheHive case** is a binder with tabs: tasks here, evidence there, and a timeline that pulls it together.

---

## 3. Side by side

| Analyst need | TheHive (this lab) | Cortex XSOAR |
|---|---|---|
| One record per investigation | **Case** | **Incident** |
| Plan the work | **Tasks** (from a case template) | **Work plan** (playbook tasks) |
| Record what you did | **Task logs** | War Room **notes** / chat |
| Evidence values | **Observables** (IOC, sighted) | **Indicators**, entries marked as **evidence** |
| Run a lookup from the case | Analyzers/responders via Cortex (off in this lab), or Shuffle | War Room **CLI** commands from integrations |
| Full history | **Timeline** + task logs | **War Room** audit trail |
| ATT&CK mapping | **TTPs** | Incident fields / MITRE content |
| Verdict | **Closing status** + summary | **Close reason** + notes |
| Templates | **Case templates** | Incident types, layouts, playbooks |

---

## 4. The same check, two ways

```mermaid
flowchart TB
    subgraph L["This lab"]
        direction LR
        l1["Run KQL in Sentinel<br/>or read the playbook comment"] --> l2["Paste result into<br/>Validate task log"] --> l3["Mark IP as IOC"]
    end
    subgraph X["XSOAR"]
        direction LR
        x1["Run command<br/>in the War Room CLI"] --> x2["Result posted<br/>to the War Room"] --> x3["Mark entry<br/>as evidence"]
    end
    L ~~~ X
```
*The habit is the same: run the check, keep the result in the incident, flag what matters.*

---

## 5. Strengths of each, honestly

| | TheHive | XSOAR War Room |
|---|---|---|
| Structure | Clear separation: tasks, observables, TTPs | Everything in one stream; filters help |
| Running tools | Needs Cortex or a SOAR alongside | Built in, from the CLI |
| Cost to learn | Free Community licence, self-hosted | Commercial product |
| Best habit it teaches | Structured tasks and evidence | Doing and documenting in one place |

---

## 6. The answer, and three facts to remember

**In the task log, with the IP as an observable. Answer B.** Different screen, same discipline.

```mermaid
flowchart LR
    F1["1️⃣ Each XSOAR incident<br/>has a War Room"] --- F2["2️⃣ TheHive: task logs +<br/>observables + timeline"] --- F3["3️⃣ Skill that transfers:<br/>keep results in the case"]
```
*Three facts to remember from Episode 08.*

---

## 7. Quick practice (answers below)

**Q1.** What is XSOAR's Playground for?

**Q2.** What's the TheHive equivalent of marking a War Room entry as evidence?

**Q3.** In one sentence, how would you describe your TheHive experience to a team that uses XSOAR?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** Testing commands outside any incident, so the incident's War Room stays clean.
- **Q2:** Adding the value as an **observable** (and flagging it **IOC**), with the finding in a task log.
- **Q3:** For example: "I worked SIEM incidents as cases with templated tasks, observables, ATT&CK TTPs and closing verdicts mirrored back to the SIEM: the same flow as War Room investigation and close reasons in XSOAR."

</details>

---

## Try it yourself (5 minutes)

Open your closed brute-force case. For each tab (details, tasks, observables, TTPs, timeline), write down where the same information would live in an XSOAR incident.

---

## What's next

You've finished **TheHive 101**, and all three deep-dive series. 🎉 Put it all together in **the full dry run**: brute force end to end, then cleanup. → [Guide 06: Dry run and cleanup](../06-dry-run-and-cleanup.md) · [Full course video](https://youtu.be/JT4phZDic5Q)

**Sources:** [XSOAR War Room overview](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSOAR/8/Cortex-XSOAR-Administrator-Guide/War-Room-Overview) · [Use the War Room in an investigation](https://cortex-docs.paloaltonetworks.com/cortex-xsoar-8-saas/investigate-and-respond-to-threats/incidents-and-indicators-investigation/investigate-an-incident/use-the-war-room-in-an-investigation) · [TheHive documentation](https://docs.strangebee.com/thehive/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Palo Alto Networks, Shuffle or Microsoft. All data in this lab is synthetic.*
