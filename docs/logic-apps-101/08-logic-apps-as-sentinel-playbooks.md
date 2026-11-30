# Logic Apps as Microsoft Sentinel Playbooks (SOAR)

> **Logic Apps 101 · Episode 08** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Put everything together: an incident opens, an automation rule runs a Logic App, and the incident is enriched before an analyst looks at it.

▶ **Watch:** [youtu.be/6OSUxf4hVsM](https://youtu.be/6OSUxf4hVsM) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`playbooks/la-pb-ip-enrich/`](../../playbooks/la-pb-ip-enrich/workflow.json), [`logic-apps/pb-pii-route/`](../../logic-apps/pb-pii-route/workflow.json), guide [04](../04-playbooks.md)

> Learning lab. Synthetic data, lab tenant only. Any containment step runs against lab test accounts only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    R["Analytics rule<br/>brute force then success"] --> I{{"Incident<br/>Medium"}}
    I --> A["Automation rule<br/>on created, title contains 'Brute force'"]
    A --> P(["la-pb-ip-enrich<br/>Sentinel incident trigger"])
    P --> X["Check IPs against BadIPs"]
    X --> U{{"Incident<br/>High, tagged, commented"}}
```
*Detect, then respond: the playbook raises the incident to High on its own.*

---

## Start with a question

You want a playbook to run **automatically** every time the brute-force rule creates an incident. What do you configure in Sentinel?

- **A.** An analytics rule with the playbook name in its KQL
- **B.** An automation rule: trigger *When incident is created*, condition on the analytics rule, action *Run playbook*
- **C.** A workbook
- **D.** A watchlist

Hold your answer.

---

## 1. Who does what

| Piece | Job | In this lab |
|---|---|---|
| **Analytics rule** | Runs KQL, creates incidents | `brute-force-then-success.kql` |
| **Automation rule** | Decides *which* incidents get *what* response | "Enrich brute-force incidents" |
| **Playbook** | A Logic App that does the response | `la-pb-ip-enrich`, `la-pb-pii-route` |

The automation rule is the switchboard. The playbook is the worker.

---

## 2. The everyday analogy: a hotel front desk

A guest reports a problem (the **incident**). The front desk has a rulebook (the **automation rule**): *"plumbing issues → call the plumber"*. The plumber (the **playbook**) arrives with the same toolkit every time and writes a note on the ticket when done.

---

## 3. Inside `la-pb-ip-enrich`

```mermaid
flowchart TB
    T(["Microsoft_Sentinel_incident"]) --> W["Get_BadIPs_watchlist<br/>run KQL: _GetWatchlist('BadIPs')"]
    W --> B["Bad_IPs<br/>list of known-bad IPs"]
    T --> E["Incident_IP_entities<br/>IP entities from the trigger"]
    E --> IP["Incident_IPs"]
    B --> M["Bad_IPs_in_incident<br/>which incident IPs are on the list?"]
    IP --> M
    M --> G["Get_incident<br/>fresh copy"]
    G --> C{"Any_bad_IP?"}
    C -->|yes| Y["Severity High, tag malicious-ip, comment"]
    C -->|no| N["Comment: no reputation hits"]
```
*Built from the same blocks as Episodes 03-05: a trigger, data actions, a condition.*

The guide also shows the **AbuseIPDB** option: an HTTP GET to the AbuseIPDB check API with your key (as a **secure input**), then Parse JSON and test `abuseConfidenceScore >= 75`. No key? The `BadIPs` watchlist from `sentinel/watchlists/BadIPs.csv` does the same job offline.

---

## 4. Inside `la-pb-pii-route`: a Switch on severity

```mermaid
flowchart TB
    T(["Microsoft_Sentinel_incident"]) --> V["Initialize_Tag, Initialize_Note"]
    V --> S{"Switch_on_severity"}
    S -->|High| H["Tag pii-high<br/>notify privacy, email owner"]
    S -->|Medium| M["Tag pii-medium<br/>owner: fix within 48 h"]
    S -->|"Low / Informational"| L["Tag pii-review<br/>comment only"]
    H --> G["Get_incident → Add_tag → Comment"]
    M --> G
    L --> G
```
*One playbook, three responses, chosen by the incident's own severity.*

---

## 5. Permissions a playbook needs

```mermaid
flowchart LR
    SN["Microsoft Sentinel"] -->|"Playbook permissions<br/>on rg-soc-lab"| PB["Playbook"]
    PB -->|"Managed identity:<br/>Microsoft Sentinel Responder"| INC["Update incidents"]
```

1. **Sentinel → Settings → Playbook permissions**: let Sentinel run playbooks in `rg-soc-lab`.
2. **Playbook identity → Microsoft Sentinel Responder** on `rg-soc-lab`, so it can tag, comment and change severity.

---

## 6. The automation rules in this lab

| Rule | Trigger | Condition | Actions | Order |
|---|---|---|---|---|
| Enrich brute-force incidents | When incident is **created** | Analytics rule name contains "Brute force" | Run `la-pb-ip-enrich`; add tag `auto-enriched` | 1 |
| Route PII incidents | When incident is **created** | Analytics rule name contains "PII exposure" | Run `la-pb-pii-route`; add tag `auto-enriched` | 2 |

> **Trigger on created only.** Shuffle updates incidents later. An "updated" trigger would run the playbook again, and again: a loop.

The `auto-enriched` tag matters later: Shuffle only picks up incidents that carry it ([Shuffle 101](../shuffle-101/README.md)).

---

## 7. The answer, and three facts to remember

**An automation rule. Answer B.**

- **A.** KQL cannot start a playbook.
- **C.** Workbooks are dashboards.
- **D.** A watchlist is data the playbook *reads*.

```mermaid
flowchart LR
    F1["1️⃣ Automation rule<br/>picks the incidents"] --- F2["2️⃣ Playbook<br/>is a Logic App"] --- F3["3️⃣ Trigger on created,<br/>not updated"]
```
*Three facts to remember from Episode 08.*

---

## 8. Quick practice (answers below)

**Q1.** Which role does the playbook's managed identity need to change an incident's severity?

**Q2.** Why does the PII playbook use a Switch instead of three separate playbooks?

**Q3.** Your playbook runs, but the incident has no new tag. Where do you look first?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Microsoft Sentinel Responder** on the resource group.
- **Q2:** One trigger, one place to maintain. The incident's severity picks the branch.
- **Q3:** The playbook's **run history** (Episode 07): find the red step. A `403` on the update step means the Responder role is missing.

</details>

---

## Try it yourself (10 minutes)

1. Post `signins.csv` and wait for the brute-force incident.
2. Open the incident → **Activity log**. Find the playbook run and the severity change.
3. Open `la-pb-ip-enrich` run history and match each step to the diagram in section 3.

---

## What's next

**Episode 09: Monitoring, Cost & Lab Clean-Up.** Keep an eye on failures and leave nothing running. ▶ [youtu.be/MfAIVEKmO0w](https://youtu.be/MfAIVEKmO0w) · [Read the guide](09-monitoring-cost-cleanup.md)

**Sources:** [Azure Logic Apps for Sentinel playbooks](https://learn.microsoft.com/azure/sentinel/automation/logic-apps-playbooks) · [Automate threat response with playbooks](https://learn.microsoft.com/azure/sentinel/automation/automate-responses-with-playbooks)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
