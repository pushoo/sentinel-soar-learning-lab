# Build Your First Detection Rule

> **Sentinel 101 · Episode 05** of *Microsoft Sentinel for Beginners* on the CISSP Coffee Shot channel.
> Turn the brute-force query into a scheduled analytics rule: entities, schedule, suppression and incident grouping, setting by setting.

▶ **Watch:** [youtu.be/yIxAG7yS1I4](https://youtu.be/yIxAG7yS1I4) · **Series:** [Sentinel 101](README.md) · **Lab files:** guide [03](../03-detections.md), [`brute-force-then-success.kql`](../../sentinel/analytics/brute-force-then-success.kql)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    Q["KQL query"] --> R["Scheduled rule<br/>every 5 min, look back 1 h"] --> A["Alert<br/>+ entities"] --> I{{"Incident<br/>Medium"}}
```
*A rule is a query plus a schedule plus instructions for what to create.*

---

## Start with a question

Your rule runs every 5 minutes and looks back 1 hour. The attack rows stay in that window for an hour. Without any extra setting, how many alerts could one attack create?

- **A.** Exactly one
- **B.** Up to about twelve, one per run, unless you turn on suppression
- **C.** None
- **D.** One per failed sign-in

Hold your answer.

---

## 1. The everyday analogy: a smoke alarm

A smoke alarm checks the air every few seconds (**schedule**), sounds when it crosses a level (**query + threshold**), and you can hush it for a while (**suppression**) so the same burnt toast doesn't ring it again and again.

---

## 2. The rule, setting by setting

Defender portal → **Microsoft Sentinel → Configuration → Analytics → Create → Scheduled query rule**.

| Setting | Value | Why |
|---|---|---|
| Name | Brute force followed by successful sign-in (Lab) | The automation rule matches on "Brute force" |
| Severity | **Medium** | The playbook raises it later (Episode 08) |
| Tactic | Credential Access (**T1110**) | ATT&CK mapping |
| Query | `brute-force-then-success.kql` | Episode 04 |
| Entities | Account → FullName = `UserPrincipalName`; IP → Address = `IPAddress` | Lets Sentinel and playbooks see *who* and *from where* |
| Custom details | `FailedCount` | Shown on the alert |
| Alert title | `Brute force then success for {{UserPrincipalName}} from {{IPAddress}}` | Each alert says what happened |
| Schedule | Every **5 minutes**, look back **1 hour** | Fast enough for a lab |
| Suppression | **On, 1 hour** | Stops the same rows re-alerting every run |
| Incident settings | Create incidents; group alerts matching **Account and IP** | One attack, one incident |

---

## 3. Entity mapping: why it matters

```mermaid
flowchart TB
    ROW["Query result row<br/>UserPrincipalName, IPAddress"] --> E1["Account entity<br/>lab.victim@…"]
    ROW --> E2["IP entity<br/>185.220.101.45"]
    E1 --> USE["Used by: incident page,<br/>playbook, Shuffle → TheHive observables"]
    E2 --> USE
```
*Without entity mapping, the playbook has no IP to check and TheHive gets no observables.*

---

## 4. Test before you save

Use **Test with current data** in the wizard to see how many alerts the rule would have raised. Scheduled rules have no "run now", so for a demo, send the CSV about five minutes before you expect the incident.

---

## 5. Suppression vs grouping

| Feature | Stops | Lab setting |
|---|---|---|
| **Suppression** | New alerts from this rule for a period after one fires | 1 hour |
| **Alert grouping** | Many incidents: related alerts join one incident | By Account and IP |

They solve different problems; you usually want both.

---

## 6. The answer, and three facts to remember

**Up to about twelve, unless suppression is on. Answer B.** An hour-long look-back, run every 5 minutes, sees the same rows about 12 times.

```mermaid
flowchart LR
    F1["1️⃣ Rule = query +<br/>schedule + output"] --- F2["2️⃣ Map entities,<br/>or nothing downstream works"] --- F3["3️⃣ Suppression stops<br/>repeat alerts"]
```
*Three facts to remember from Episode 05.*

---

## 7. Quick practice (answers below)

**Q1.** Which two entities does the brute-force rule map?

**Q2.** Why is the rule's severity Medium, not High?

**Q3.** You saved the rule and posted the CSV, but no incident after 2 minutes. Is something broken?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Account** (UserPrincipalName) and **IP** (IPAddress).
- **Q2:** So the playbook can raise it to High when the IP is known-bad, which shows automation working.
- **Q3:** Probably not. The rule runs every 5 minutes, and new rows can take a few minutes to land. Wait a few more minutes.

</details>

---

## Try it yourself (15 minutes)

1. Create the rule with the settings in section 2.
2. Use **Test with current data** and confirm one result.
3. Post a fresh `signins.csv` and wait for the incident. Open it and check the Account and IP entities.

---

## What's next

**Episode 06: Investigate an Incident.** Read the incident like an analyst. ▶ [youtu.be/28lvzVzgyEM](https://youtu.be/28lvzVzgyEM) · [Read the guide](06-investigate-an-incident.md)

**Sources:** [Create scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/create-analytics-rules) · [Map data fields to entities](https://learn.microsoft.com/azure/sentinel/map-data-fields-to-entities)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
