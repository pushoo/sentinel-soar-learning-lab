# Logic Apps Monitoring, Cost & Lab Clean-Up

> **Logic Apps 101 · Episode 09** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Know when a workflow fails without opening the portal, know what it costs, and tear the lab down cleanly.

▶ **Watch:** [youtu.be/MfAIVEKmO0w](https://youtu.be/MfAIVEKmO0w) · **Series:** [Logic Apps 101](README.md) · **Lab files:** guide [06](../06-dry-run-and-cleanup.md), guide [00](../00-prerequisites.md) (budget alert)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    M["👀 Monitor<br/>failed runs alert you"] --> C["💲 Cost<br/>budget alert + cost analysis"] --> D["🧹 Clean up<br/>one command"]
```
*Watch it, cap it, delete it.*

---

## Start with a question

You've finished the lab for today and want to be sure **nothing** keeps billing: two ingest Logic Apps, two playbooks, the DCRs and the workspace, all in `rg-soc-lab`. What is the safest single action?

- **A.** Disable each Logic App
- **B.** Delete the resource group `rg-soc-lab`
- **C.** Delete the Logic Apps' run history
- **D.** Stop the Sentinel trial

Hold your answer.

---

## 1. Monitoring: don't wait to notice

| Level | What you get | How |
|---|---|---|
| **Run history** | Every run, step by step | Built in (Episode 07) |
| **Metrics** | Runs started, succeeded, failed, action latency | Logic App → **Metrics** |
| **Alert on failures** | An email when *Runs Failed* > 0 | Logic App → **Alerts → Create alert rule** |
| **Diagnostic settings** | Run and action events sent to Log Analytics, queryable with KQL | Logic App → **Diagnostic settings** → your workspace |

```mermaid
flowchart TB
    LA["Logic App"] -->|"metric: Runs Failed"| AR["Alert rule<br/>threshold > 0, every 5 min"]
    AR --> AG["Action group<br/>email / Teams"]
    LA -->|"diagnostic settings"| LAW[("law-soc-lab")]
    LAW --> KQL["KQL: failed runs by workflow"]
```
*Metrics alert you fast. Logs let you look back and spot patterns.*

> Sending diagnostics to the same workspace as your Sentinel lab is handy for learning, but it is ingested data too. Keep it small.

---

## 2. The everyday analogy: leaving the house

Before a trip you check that the oven is off (**monitoring**), you know roughly what the electricity bill will be (**cost**), and you lock the door and take the keys (**cleanup**). Forget any one and you get a surprise later.

---

## 3. Cost: what actually bills in this lab

| Resource | Bills for | Lab estimate |
|---|---|---|
| Logic Apps (Consumption) | Each trigger, action and connector call | A few cents at this volume |
| Log Analytics + Sentinel | Data ingested and kept | Covered by the 31-day trial (10 GB/day) on a new workspace |
| DCRs | Nothing on their own | $0 |
| Shuffle + TheHive VM | Compute while running, disk always | Stop it between sessions |

```mermaid
flowchart TB
    B["Budget on rg-soc-lab<br/>e.g. $5"] --> A50["Email at 50%"]
    B --> A100["Email at 100%"]
    CA["Cost analysis<br/>group by Resource"] --> W["Which resource<br/>is spending?"]
```
*A budget doesn't stop spending. It tells you early.*

Set it once: **Cost Management → Budgets → Add**, scope `rg-soc-lab`.

---

## 4. Pause vs delete

| Action | Stops billing for | Keeps |
|---|---|---|
| **Disable** a Logic App | New runs | The workflow, history, identity |
| **Stop** the VM | Compute | Disk (still billed), Docker volumes |
| **Delete** the resource group | Everything inside it | Nothing |

Use **disable** between recording sessions. Use **delete** when you're done.

---

## 5. Clean-up, in order

```mermaid
flowchart TB
    S1["1. Rotate anything shown on screen<br/>AbuseIPDB key, TheHive API key, client secret"] --> S2
    S2["2. Delete rg-soc-lab<br/>workspace, Logic Apps, DCRs, storage"] --> S3
    S3["3. Delete the Shuffle app registration"] --> S4
    S4["4. docker compose down -v, then delete the VM"] --> S5
    S5["5. Remove the lab victim user if not needed"]
```
*From guide 06. Rotate first, so a leaked key is useless even before you delete.*

```bash
az group delete --name rg-soc-lab --yes --no-wait   # workspace, Logic Apps, DCRs, storage
az ad app delete --id "$APP_ID"                     # the Shuffle app registration
```

Deleting a Logic App deletes its **system-assigned identity** too (Episode 06), so no orphaned permissions are left behind. The app registration lives in Entra ID, not in the resource group, which is why it needs its own command.

---

## 6. The answer, and three facts to remember

**Delete the resource group. Answer B.** One command removes every billable piece inside it.

- **A.** Stops runs, but the workspace keeps billing once the trial ends.
- **C.** History is not what costs money.
- **D.** The trial ending makes things *start* billing.

```mermaid
flowchart LR
    F1["1️⃣ Alert on<br/>Runs Failed"] --- F2["2️⃣ Budget alert<br/>on the resource group"] --- F3["3️⃣ One resource group<br/>= one-command cleanup"]
```
*Three facts to remember from Episode 09.*

---

## 7. Quick practice (answers below)

**Q1.** Which metric would you alert on to hear about broken workflows?

**Q2.** Why does the Shuffle app registration need its own delete command?

**Q3.** True or false: a budget alert stops resources when the budget is reached.

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Runs Failed** (greater than 0).
- **Q2:** App registrations live in Entra ID, outside any resource group.
- **Q3:** False. It notifies you; it does not stop anything.

</details>

---

## Try it yourself (10 minutes)

1. Create an alert rule on `la-ingest-signins`: **Runs Failed > 0**, email yourself.
2. Break the ingestion URL (Episode 07), post the CSV, and wait for the email. Fix it.
3. When you're finished with the whole series: run the cleanup commands above and confirm `rg-soc-lab` is gone.

---

## What's next

You've finished **Logic Apps 101**. 🎉 Next, see what happens after the playbook: **Shuffle 101, Episode 01: What Is SOAR?** ▶ [youtu.be/1i_kBLCBN74](https://youtu.be/1i_kBLCBN74) · [Read the guide](../shuffle-101/01-what-is-soar-shuffle.md)

**Sources:** [Monitor Logic Apps](https://learn.microsoft.com/azure/logic-apps/monitor-logic-apps) · [Set up Azure Monitor logs for Logic Apps](https://learn.microsoft.com/azure/logic-apps/monitor-workflows-collect-diagnostic-data) · [Create a budget](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
