# What's Next for Sentinel, plus Lab Cleanup

> **Sentinel 101 · Episode 10** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Where to go after the basics, what to learn next, and how to remove the lab so nothing keeps billing.

▶ **Watch:** [youtu.be/slo-I0ywUzY](https://youtu.be/slo-I0ywUzY) · **Series:** [Sentinel 101](README.md) · **Lab files:** guide [06](../06-dry-run-and-cleanup.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    D["✅ Done in Sentinel 101<br/>collect, detect, investigate,<br/>respond, visualise"] --> N["➡️ Next<br/>Logic Apps 101 → Shuffle 101 → TheHive 101"]
    D --> C["🧹 Or clean up<br/>one resource group"]
```
*Keep building, or tear it down cleanly.*

---

## Start with a question

You're finished with Sentinel for now. Which single command removes the workspace, Logic Apps, DCRs and tables in one go?

- **A.** `az monitor log-analytics workspace delete`
- **B.** `az group delete --name rg-soc-lab`
- **C.** Disable the analytics rules
- **D.** Let the free trial expire

Hold your answer.

---

## 1. What you built

| Episode | Skill | Lab artefact |
|---|---|---|
| 01-02 | SIEM basics, workspace, pricing | `law-soc-lab` with Sentinel |
| 03 | Bring data in | `SignInDemo_CL`, DCR + transform |
| 04-05 | KQL and detection | Brute-force rule |
| 06 | Investigation | Scoping queries, comments |
| 07-08 | Automation | Automation rules, `la-pb-ip-enrich` |
| 09 | Visualisation | "SOC Lab overview" workbook |

---

## 2. The everyday analogy: finishing driving lessons

You can drive now. Next you learn motorways and night driving (**deeper topics**), and when you return the rental car, you hand back every key (**cleanup**).

---

## 3. What to learn next

```mermaid
flowchart TB
    A["This repo"] --> B["Logic Apps 101<br/>the playbook engine"] --> C["Shuffle 101<br/>open-source SOAR"] --> D["TheHive 101<br/>case management"]
    A --> E["Sentinel topics<br/>hunting, UEBA, threat intelligence,<br/>data lake tier"]
    A --> F["Certification<br/>SC-200 Security Operations Analyst"]
```

- **The rest of this lab:** [Logic Apps 101](../logic-apps-101/README.md), [Shuffle 101](../shuffle-101/README.md), [TheHive 101](../thehive-101/README.md), then use case 2 (PII exposure).
- **Defender portal:** Sentinel in the Azure portal is set to retire on **March 31, 2027**. Do your practice in the Defender portal.
- **CISSP link:** everything here maps to **Domain 7, Security Operations**: logging and monitoring, incident management, and automation.

---

## 4. Cleanup, in order

```mermaid
flowchart TB
    S1["1. Rotate anything shown on screen<br/>keys, secrets"] --> S2["2. az group delete rg-soc-lab"]
    S2 --> S3["3. Delete the Shuffle app registration<br/>(if you built it)"]
    S3 --> S4["4. Stop / delete the Docker host"]
    S4 --> S5["5. Remove the lab victim user<br/>if no longer needed"]
```

```bash
az group delete --name rg-soc-lab --yes --no-wait   # workspace, Logic Apps, DCRs, storage
az ad app delete --id "$APP_ID"                     # only if you created the Shuffle app
```

The budget alert you set in Episode 02 lives on the resource group, so it goes with it.

---

## 5. The answer, and three facts to remember

**Delete the resource group. Answer B.**

- **A** removes the workspace but leaves Logic Apps and DCRs.
- **C** stops new alerts; data and resources stay.
- **D** is the opposite: after the trial, ingestion starts billing.

```mermaid
flowchart LR
    F1["1️⃣ Four jobs:<br/>collect, detect,<br/>investigate, respond"] --- F2["2️⃣ Next: Logic Apps,<br/>Shuffle, TheHive 101"] --- F3["3️⃣ One resource group<br/>= one-command cleanup"]
```
*Three facts to remember from Episode 10.*

---

## 6. Quick practice (answers below)

**Q1.** Which CISSP domain does this lab map to?

**Q2.** Why is the Shuffle app registration deleted separately?

**Q3.** Where should you practise Sentinel from now on: the Azure portal or the Defender portal?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Domain 7, Security Operations.**
- **Q2:** App registrations live in Entra ID, outside any resource group.
- **Q3:** The **Defender portal**.

</details>

---

## Try it yourself (10 minutes)

1. Run the [dry-run checklist](../06-dry-run-and-cleanup.md) once, end to end.
2. When you're done with the whole lab, run the cleanup commands and confirm `rg-soc-lab` is gone.

---

## What's next

Carry on with **[Logic Apps 101](../logic-apps-101/README.md)**, starting at Episode 01: What Is a Logic App? ▶ [youtu.be/dQnlrZtfzyk](https://youtu.be/dQnlrZtfzyk) · Or watch the [full course (32 min)](https://youtu.be/JT4phZDic5Q).

**Sources:** [Sentinel in the Azure portal retirement timeline](https://learn.microsoft.com/azure/sentinel/whats-new) · [Exam SC-200](https://learn.microsoft.com/credentials/certifications/security-operations-analyst/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
