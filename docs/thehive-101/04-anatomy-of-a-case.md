# Anatomy of a TheHive Case: Observables, Tasks, TTPs & Timeline

> **TheHive 101 · Episode 04** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Open the brute-force case Shuffle created and take it apart, tab by tab: what each field means and where the data came from.

▶ **Watch:** [youtu.be/bgHh1iAGdqw](https://youtu.be/bgHh1iAGdqw) · **Series:** [TheHive 101](README.md) · **Lab files:** [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py), [`csv-to-thehive.md`](../csv-to-thehive.md), guide [05](../05-shuffle-thehive.md) (5.3, 5.5)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart TB
    C["📁 Case #12<br/>Brute force then success"]
    C --> D["Details<br/>title, severity, TLP, PAP, tags, assignee"]
    C --> T["Tasks<br/>work to do, with logs"]
    C --> O["Observables<br/>IP, mail, hostname…"]
    C --> P["TTPs<br/>MITRE ATT&CK"]
    C --> TL["Timeline<br/>what happened, when"]
```
*Five parts of every case.*

---

## Start with a question

Shuffle added the IP `185.220.101.45` to the case. Where does it appear, and what does marking it **IOC** mean?

- **A.** In Tasks; it means the task is done
- **B.** In Observables; it marks the value as an indicator of compromise for this case
- **C.** In TTPs; it maps the IP to ATT&CK
- **D.** In the title; it's just text

Hold your answer.

---

## 1. The everyday analogy: a detective's case file

The front page (**details**) says what the case is and how serious. The to-do list clipped inside (**tasks**) says who checks what. The evidence bags (**observables**) hold the fingerprints and phone numbers. The charge sheet (**TTPs**) says which crimes it looks like. The diary (**timeline**) records what happened when.

---

## 2. Details

| Field | In the lab case | Comes from |
|---|---|---|
| **Title** | "Brute force then success for lab.victim@… from 185.220.101.45" | Sentinel `properties.title` |
| **Severity** | 3 (High) | Sentinel severity, after the playbook raised it |
| **Tags** | `sentinel`, `sentinel-7` | Incident number |
| **Description** | Incident description + link to the incident | `incidentUrl` |
| **TLP / PAP** | Defaults | How widely info may be shared / how actively you may act on it |
| **Assignee** | Empty until an analyst takes it | Episode 05 |

Severity scale: **1 Low, 2 Medium, 3 High, 4 Critical**.

---

## 3. Observables

```mermaid
flowchart LR
    E1["Sentinel IP entity"] --> O1["ip: 185.220.101.45"]
    E2["Sentinel Account entity"] --> O2["mail: lab.victim@yourlab…"]
    E3["Sentinel Host entity (PII)"] --> O3["hostname"]
```
*Entities become observables, one per value.*

Each observable has a **data type** (ip, mail, hostname, filename, domain, url, hash, other…), the value, and flags:

| Flag | Means |
|---|---|
| **IOC** | This value is an indicator of compromise in this case |
| **Sighted** | It was actually seen in your environment |

TheHive also shows when the same observable appears in **other cases**, which is how you spot a campaign.

---

## 4. Tasks

Tasks split the work. Each has a status (**Waiting → In progress → Completed**, or Cancelled), an assignee, and a **task log** where you record what you did.

For PII incidents, Shuffle applies the **"PII Exposure"** template, which creates:

```mermaid
flowchart LR
    T1["1. Validate"] --> T2["2. Contain"] --> T3["3. Notify the<br/>data owner"] --> T4["4. Privacy officer<br/>review"] --> T5["5. Close"]
```
*From guide 05, section 5.5. Due dates follow severity: High 4 h, Medium 48 h, Low 5 days, Informational 14 days.*

---

## 5. TTPs

A **TTP** links the case to a MITRE ATT&CK technique, with a tactic and when it happened. For the brute-force use case:

| Tactic | Technique |
|---|---|
| Credential Access | **T1110** Brute Force |
| Initial Access / Persistence | **T1078** Valid Accounts (the login that succeeded) |

TTPs make cases searchable by behaviour and feed dashboards (Episode 07).

---

## 6. Timeline

The timeline puts the case's events in order: creation, task changes, observables added, and the dates of TTPs. It's where you reconstruct the story for the closing summary.

---

## 7. The answer, and three facts to remember

**In Observables; IOC marks it as an indicator of compromise. Answer B.**

```mermaid
flowchart LR
    F1["1️⃣ Observables =<br/>evidence values"] --- F2["2️⃣ Tasks =<br/>work + logs"] --- F3["3️⃣ TTPs =<br/>ATT&CK mapping"]
```
*Three facts to remember from Episode 04.*

---

## 8. Quick practice (answers below)

**Q1.** Which observable type does a Sentinel Account entity become?

**Q2.** What severity number is **Critical**, and which lab incidents get it?

**Q3.** Which ATT&CK technique covers "many failed logins, then one success"?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** `mail` (`other` if there's no UPN suffix).
- **Q2:** **4.** PII incidents with the high-risk override (Shuffle 101, Episode 06).
- **Q3:** **T1110 Brute Force**, followed by **T1078 Valid Accounts** for the successful login.

</details>

---

## Try it yourself (10 minutes)

1. Open the brute-force case. Find the `sentinel-<N>` tag and follow the link to the Sentinel incident.
2. In **Observables**, mark the IP as **IOC**.
3. In **TTPs**, add **T1110** (Credential Access).

---

## What's next

**Episode 05: Working a Case.** Take it, work the tasks, record the evidence. ▶ [youtu.be/rxlVnjg9c5U](https://youtu.be/rxlVnjg9c5U) · [Read the guide](05-working-a-case.md)

**Sources:** [TheHive case documentation](https://docs.strangebee.com/thehive/user-guides/analyst-corner/cases/about-cases/) · [MITRE ATT&CK T1110](https://attack.mitre.org/techniques/T1110/) · [MITRE ATT&CK T1078](https://attack.mitre.org/techniques/T1078/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
