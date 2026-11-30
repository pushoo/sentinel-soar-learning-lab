# Working a TheHive Case as a SOC Analyst

> **TheHive 101 · Episode 05** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Work the brute-force case the way an analyst would: take it, plan the tasks, check the evidence, contain on the lab account, and write it all down.

▶ **Watch:** [youtu.be/rxlVnjg9c5U](https://youtu.be/rxlVnjg9c5U) · **Series:** [TheHive 101](README.md) · **Lab files:** [`use-cases/01-brute-force.md`](../use-cases/01-brute-force.md), [`sentinel/analytics/brute-force-then-success.kql`](../../sentinel/analytics/brute-force-then-success.kql)

> Learning lab. Synthetic data. Any containment runs against the lab test account only.

```mermaid
flowchart LR
    A["1. Take it<br/>assign, In progress"] --> B["2. Plan<br/>add tasks"] --> C["3. Investigate<br/>evidence in task logs"] --> D["4. Contain<br/>lab account only"] --> E["5. Ready to close<br/>Episode 06"]
```
*Five moves, all recorded inside the case.*

---

## Start with a question

You checked the attacker IP against the `BadIPs` watchlist and found a match. Where should that finding go so the next analyst on shift can see it?

- **A.** In a chat message to your team
- **B.** In the task log of the relevant task, with the IP marked as IOC
- **C.** In your personal notes
- **D.** Nowhere; the playbook already knows

Hold your answer.

---

## 1. The everyday analogy: a mechanic's job card

A mechanic takes the card (**assign**), lists the checks (**tasks**), writes what they found on each line (**task logs**), replaces the part (**contain**), and signs it off (**close**). The next mechanic can pick it up mid-job because everything is on the card.

---

## 2. Take it

- **Assign** the case to yourself.
- Set the status to **In progress**, so the team sees it's being worked.
- Read the description and follow the link to the Sentinel incident.

---

## 3. Plan: tasks for a brute-force case

```mermaid
flowchart TB
    T1["Validate<br/>real attack or test noise?"] --> T2["Scope<br/>which accounts, which IPs, when?"]
    T2 --> T3["Contain<br/>lab victim: revoke sessions, reset password"]
    T3 --> T4["Document<br/>summary for closing"]
```
*Add these as tasks, or build a "Brute force" case template once and reuse it.*

---

## 4. Investigate: evidence goes in task logs

| Check | Where | Record in |
|---|---|---|
| Is the IP known-bad? | Playbook comment on the Sentinel incident, `BadIPs` watchlist | *Validate* log; mark IP **IOC** |
| How many failures, then success? | Sentinel, `SignInDemo_CL` (KQL below) | *Scope* log |
| Other accounts from the same IP? | Same query, without the user filter | *Scope* log; add new observables |
| Seen in other cases? | Observable → related cases | *Validate* log |

```kusto
SignInDemo_CL
| where IPAddress == "185.220.101.45"
| summarize Failures = countif(ResultType != 0), Successes = countif(ResultType == 0),
            First = min(TimeGenerated), Last = max(TimeGenerated) by UserPrincipalName
```

> Write the **result**, not just "checked". *"38 sign-ins from the IP: 37 failures, then 1 success for lab.victim, about 2 minutes apart start to end."* is useful at 3 a.m. "Checked logs" is not.

---

## 5. Contain (lab only)

On the **lab victim account only**: revoke sessions and reset the password in Entra ID. Record what you did, when, and the result in the *Contain* task log. Never run containment against a real user in a learning lab.

---

## 6. Keep the case honest

```mermaid
flowchart LR
    S["Severity right?<br/>raise if scope grows"] --- O["Observables complete?<br/>new IPs, accounts"] --- P["TTPs added?<br/>T1110, T1078"] --- K["Tasks completed<br/>or cancelled with reason"]
```
*Before you move to closing, every box should be true.*

---

## 7. The answer, and three facts to remember

**In the task log, with the IP marked as IOC. Answer B.** The case is the team's memory; chat and personal notes are not.

```mermaid
flowchart LR
    F1["1️⃣ Assign +<br/>In progress first"] --- F2["2️⃣ Results go in<br/>task logs"] --- F3["3️⃣ Contain only<br/>lab accounts"]
```
*Three facts to remember from Episode 05.*

---

## 8. Quick practice (answers below)

**Q1.** Why set the case to In progress before you start?

**Q2.** You find a second account attacked from the same IP. What two things do you update in the case?

**Q3.** Rewrite this task log entry to be useful: "looked at sign-ins".

<details>
<summary><b>Show answers</b></summary>

- **Q1:** So nobody else starts the same work, and the timeline shows when work began.
- **Q2:** Add the account as an **observable**, and note it in the *Scope* task log (and raise severity if the impact grew).
- **Q3:** For example: "SignInDemo_CL, IP 185.220.101.45: 37 failures then 1 success for lab.victim within about 2 minutes. No other accounts."

</details>

---

## Try it yourself (20 minutes)

1. Assign the brute-force case to yourself and set it **In progress**.
2. Add the four tasks above. Run the KQL and paste the result into the *Scope* log.
3. Revoke sessions for the lab victim in Entra ID and log it in *Contain*. Leave the case open for Episode 06.

---

## What's next

**Episode 06: Closing a Case with a Verdict.** True positive, summary, and the mirror back to Sentinel. ▶ [youtu.be/B4AqULFARwc](https://youtu.be/B4AqULFARwc) · [Read the guide](06-closing-a-case.md)

**Sources:** [TheHive tasks](https://docs.strangebee.com/thehive/user-guides/analyst-corner/tasks/about-tasks/) · [Revoke user sessions in Entra ID](https://learn.microsoft.com/entra/identity/users/users-revoke-access)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by StrangeBee, Shuffle or Microsoft. All data in this lab is synthetic.*
