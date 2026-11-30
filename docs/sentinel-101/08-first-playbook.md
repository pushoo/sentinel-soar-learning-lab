# Build Your First Playbook (SOAR)

> **Sentinel 101 · Episode 08** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Build `la-pb-ip-enrich`: when a brute-force incident opens, check the attacker IP and raise the incident to High on its own.

▶ **Watch:** [youtu.be/SYzhfloBA58](https://youtu.be/SYzhfloBA58) · **Series:** [Sentinel 101](README.md) · **Lab files:** [`playbooks/la-pb-ip-enrich/workflow.json`](../../playbooks/la-pb-ip-enrich/workflow.json), [`sentinel/watchlists/BadIPs.csv`](../../sentinel/watchlists/BadIPs.csv), guide [04](../04-playbooks.md)

> Learning lab. Synthetic data. Any containment runs against lab test accounts only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    T(["Sentinel incident trigger"]) --> E["Get IP entities"]
    E --> C{"IP on BadIPs<br/>watchlist?"}
    C -->|"yes"| Y["Severity High<br/>tag malicious-ip, comment"]
    C -->|"no"| N["Comment:<br/>no reputation hits"]
```
*Trigger, look up, decide, update. That's most playbooks.*

---

## Start with a question

Your playbook updates the incident, but the run fails with `403` on that step. What's missing?

- **A.** A workbook
- **B.** The **Microsoft Sentinel Responder** role for the playbook's managed identity, on the resource group
- **C.** A higher severity on the rule
- **D.** A KQL `join`

Hold your answer.

---

## 1. The everyday analogy: a bouncer's list

A guest arrives (**incident**). The bouncer checks the name against the banned list (**watchlist**). On the list? Call security and flag them (**severity High, tag**). Not on it? Note "checked, clear" (**comment**).

---

## 2. Before you build: the watchlist

No API key needed. Upload [`BadIPs.csv`](../../sentinel/watchlists/BadIPs.csv) as a watchlist:

| Setting | Value |
|---|---|
| Name / alias | `BadIPs` |
| Search key | `IP` |
| Contains | `185.220.101.45` (the lab attacker) and a fake documentation-range IP |

In KQL: `_GetWatchlist('BadIPs')`. Prefer real reputation data? The guide shows the **AbuseIPDB** option (score ≥ 75), with the key as a **secure input**.

---

## 3. Build it

```mermaid
flowchart TB
    S1["1. Sentinel → Automation → Create →<br/>Playbook with incident trigger"] --> S2["2. Identity: system assigned, On"]
    S2 --> S3["3. Role: Microsoft Sentinel Responder<br/>on rg-soc-lab"]
    S3 --> S4["4. Settings → Playbook permissions:<br/>allow rg-soc-lab"]
    S4 --> S5["5. Add the steps, or paste workflow.json<br/>in code view"]
    S5 --> S6["6. Automation rule:<br/>run it on brute-force incidents"]
```

The steps in [`workflow.json`](../../playbooks/la-pb-ip-enrich/workflow.json):

| Step | Does |
|---|---|
| `Microsoft_Sentinel_incident` | Trigger: receives the whole incident, entities included |
| `Get_BadIPs_watchlist` → `Bad_IPs` | Reads the watchlist into a list |
| `Incident_IP_entities` → `Incident_IPs` | Pulls the IPs out of the incident |
| `Bad_IPs_in_incident` | Keeps incident IPs that are on the list |
| `Get_incident` | Fresh copy before updating |
| `Any_bad_IP` | Condition: High + tag + comment, or "no hits" comment |

Deeper dive on each block: [Logic Apps 101, Episode 08](../logic-apps-101/08-logic-apps-as-sentinel-playbooks.md).

---

## 4. Wire it up and test

Automation rule: incident **created**, analytics rule name contains "Brute force", action **Run playbook `la-pb-ip-enrich`**, plus tag `auto-enriched`.

Post `signins.csv`. Within minutes the incident should go **Medium → High** with a `malicious-ip` tag and a comment.

---

## 5. The answer, and three facts to remember

**The Microsoft Sentinel Responder role. Answer B.** Reading the incident comes with the trigger; changing it needs permission.

```mermaid
flowchart LR
    F1["1️⃣ Playbook =<br/>Logic App + Sentinel trigger"] --- F2["2️⃣ Identity + Responder role<br/>+ playbook permissions"] --- F3["3️⃣ Automation rule<br/>runs it"]
```
*Three facts to remember from Episode 08.*

---

## 6. Quick practice (answers below)

**Q1.** What is the watchlist's search key?

**Q2.** Name the two permission steps besides the Responder role.

**Q3.** The playbook ran and commented "no reputation hits". Why might that be, in this lab?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** `IP`.
- **Q2:** Turn on the **system-assigned identity**, and allow Sentinel to run playbooks in `rg-soc-lab` (**Settings → Playbook permissions**).
- **Q3:** The watchlist wasn't uploaded (or has a different alias), or you changed `--attacker-ip` in the generator.

</details>

---

## Try it yourself (20 minutes)

1. Upload the `BadIPs` watchlist.
2. Create the playbook and automation rule as above.
3. Post `signins.csv`, open the incident and find the severity change in the activity log.

---

## What's next

**Episode 09: Build a Workbook Dashboard with KQL.** See the attack, not just read it. ▶ [youtu.be/qkf5jS9THj4](https://youtu.be/qkf5jS9THj4) · [Read the guide](09-workbook-dashboard.md)

**Sources:** [Create and manage playbooks](https://learn.microsoft.com/azure/sentinel/automation/create-playbooks) · [Watchlists](https://learn.microsoft.com/azure/sentinel/watchlists)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
