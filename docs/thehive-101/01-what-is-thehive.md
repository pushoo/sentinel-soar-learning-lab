# What Is TheHive? Case Management for SOC Analysts

> **TheHive 101 · Episode 01** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Where the analyst actually works: what a case-management platform does, what TheHive is made of, and how it fits into this lab.

▶ **Watch:** [youtu.be/aeD8neImKjI](https://youtu.be/aeD8neImKjI) · **Series:** [TheHive 101](README.md) · **Lab files:** [`soar/thehive/docker-compose.yml`](../../soar/thehive/docker-compose.yml), [`soar/install-thehive.sh`](../../soar/install-thehive.sh), guide [05](../05-shuffle-thehive.md)

> Learning lab. Synthetic data. Change the default admin password immediately.

```mermaid
flowchart LR
    S["🛡️ Sentinel<br/>incident"] --> SH["🔀 Shuffle"] --> C["🐝 TheHive case<br/>tasks · observables · TTPs"]
    C --> A["👩‍💻 Analyst<br/>investigates, decides"]
    A --> V["Verdict<br/>True / False Positive"]
    V -.-> SH
    classDef hive fill:#fff4ce,stroke:#c19c00,color:#000;
    class C hive;
```
*Sentinel finds it. Shuffle moves it. TheHive is where a person works it.*

---

## Start with a question

Your SIEM creates good incidents, but analysts track their investigation steps in a spreadsheet and share evidence in chat. What does a case-management platform like TheHive add?

- **A.** More detection rules
- **B.** One shared record per investigation: tasks, evidence, timeline, owner and verdict
- **C.** Log storage
- **D.** Endpoint protection

Hold your answer.

---

## 1. What TheHive is

**TheHive** is a security incident response and case-management platform, developed by **StrangeBee**. Analysts collaborate on **cases**, split the work into **tasks**, record evidence as **observables**, map behaviour to **MITRE ATT&CK** with **TTPs**, and close with a verdict.

| Building block | One line |
|---|---|
| **Alert** | Something a source reports; may become a case (Episode 03) |
| **Case** | One investigation |
| **Task** | One piece of work inside a case, with its own log |
| **Observable** | A piece of evidence: IP, email, hostname, file name… |
| **TTP** | An ATT&CK technique seen in the case |

---

## 2. The everyday analogy: a hospital patient chart

A patient (the **incident**) arrives from triage (**Sentinel**). The chart (the **case**) holds the test orders (**tasks**), the results (**observables**), the diagnosis codes (**TTPs**), who is treating them, and finally the discharge note (**closing summary**). Every doctor on shift reads the same chart.

---

## 3. What it runs on in this lab

```mermaid
flowchart TB
    U["💻 Browser, your IP only"] -->|":9000"| TH["thehive<br/>strangebee/thehive 5.6"]
    SH["Shuffle<br/>(private IP)"] -->|":9000 API"| TH
    TH --> CA[("cassandra<br/>case data")]
    TH --> ES[("elasticsearch<br/>search index")]
    TH --> FS[("thehive-files<br/>attachments")]
```
*Three containers, memory-capped to about 4 GB in total.*

From [`docker-compose.yml`](../../soar/thehive/docker-compose.yml): Cassandra (1.6 GB cap), Elasticsearch (1.2 GB cap), TheHive (1.5 GB cap). It is deliberately **not** a production layout: no TLS, single node, no backups. The Cortex integration is turned off (`--no-config-cortex`) to keep the lab small.

---

## 4. Licence: what you need

TheHive 5.3 and later need a licence, or the UI is read-only. StrangeBee's **Community licence is free** for non-commercial, non-production use (students, researchers, home labs), with **2 users and 1 organisation**. That fits this lab: one analyst, plus the account Shuffle uses.

---

## 5. First login checklist

| Step | Why |
|---|---|
| Open `http://<host>:9000` from your IP | Port locked to you (Shuffle 101, Episode 02) |
| Log in as `admin@thehive.local` / `secret` and **change it immediately** | Default credentials are public knowledge |
| Apply the Community licence | Otherwise read-only |
| Create organisation `SOC-Lab`, an analyst, and an API key for Shuffle | Episode 02 |

---

## 6. The answer, and three facts to remember

**One shared record per investigation. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Case = one<br/>investigation"] --- F2["2️⃣ Tasks, observables,<br/>TTPs live in it"] --- F3["3️⃣ Community licence:<br/>2 users, 1 org"]
```
*Three facts to remember from Episode 01.*

---

## 7. Quick practice (answers below)

**Q1.** Which two data stores does TheHive use in this lab?

**Q2.** What happens if TheHive 5.3+ has no licence?

**Q3.** In this lab, who creates the case: the analyst, Sentinel, or Shuffle?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Cassandra** (data) and **Elasticsearch** (index). Files go to a volume.
- **Q2:** The UI is read-only.
- **Q3:** **Shuffle**, through the API. The analyst works it from there.

</details>

---

## Try it yourself (15 minutes)

1. Run `bash soar/install-thehive.sh` and wait for `docker compose ps` to show all three containers up.
2. Log in, change the admin password, and apply the Community licence.
3. Run `docker stats --no-stream` and check each container stays under its cap.

---

## What's next

**Episode 02: Organisations, Users & Roles.** Set up `SOC-Lab` and the Shuffle account. ▶ [youtu.be/M0yQtQj4jRc](https://youtu.be/M0yQtQj4jRc) · [Read the guide](02-organisations-users-roles.md)

**Sources:** [TheHive documentation](https://docs.strangebee.com/thehive/) · [StrangeBee](https://strangebee.com/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
