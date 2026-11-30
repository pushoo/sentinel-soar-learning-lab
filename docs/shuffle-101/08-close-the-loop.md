# Shuffle Workflow: Close the Loop Back to Microsoft Sentinel

> **Shuffle 101 · Episode 08** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> The analyst closes the case in TheHive. Shuffle finds it, closes the matching Sentinel incident with the right classification, and marks the case so it is never processed twice.

▶ **Watch:** [youtu.be/-Glcdm8jkMI](https://youtu.be/-Glcdm8jkMI) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`thehive_closed_to_sentinel.py`](../../soar/shuffle/thehive_closed_to_sentinel.py), guide [05](../05-shuffle-thehive.md) (section 5.4)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart TB
    A["👩‍💻 Analyst closes case #12<br/>True Positive"] --> W["Shuffle Workflow 2<br/>webhook or poll"]
    W --> F["Find closed cases tagged sentinel,<br/>not yet sentinel-closed"]
    F --> M["Read tag sentinel-7<br/>→ Sentinel incident #7"]
    M --> G["GET incident (etag)"]
    G --> P["PUT status Closed,<br/>classification TruePositive"]
    P --> C["Comment: closed from TheHive case #12"]
    C --> T["Tag case sentinel-closed"]
```
*"Closed in one place, closed everywhere."*

---

## Start with a question

Workflow 2 polls TheHive every minute. Case #12 was closed and mirrored at 14:05. At 14:06 the poll sees case #12 again. What stops it from closing the incident a second time?

- **A.** Sentinel ignores PUTs on closed incidents
- **B.** After a successful mirror, the case gets the tag `sentinel-closed`, and the workflow skips cases with that tag
- **C.** TheHive hides closed cases from the API
- **D.** Nothing

Hold your answer.

---

## 1. The everyday analogy: a library return slot

You drop a book in the return slot (**close the case**). The librarian scans it back in the system (**close the incident**) and puts a "returned" sticker on the slip (**`sentinel-closed` tag**) so it is never scanned twice.

---

## 2. Two ways to start it

| Option | How | When |
|---|---|---|
| **Webhook** | A TheHive notification calls Shuffle's webhook when a case closes | Instant; needs notifications on your licence |
| **Poll** | Schedule every minute, query TheHive for closed cases | Always works; up to a minute's delay. **The repo's script does this.** |

---

## 3. Step by step through the code

```mermaid
flowchart TB
    Q["1. TheHive query: listCase"] --> FI{"stage Closed<br/>and tag sentinel<br/>and not sentinel-closed?"}
    FI -->|"no"| SK["Skip"]
    FI -->|"yes"| TK["Token for Azure<br/>(only if there is work)"]
    TK --> NUM["Number from tag sentinel-N"]
    NUM --> CL["Map status → classification"]
    CL --> PUT["GET etag, PUT Closed,<br/>add comment"]
    PUT --> OK{"PUT ok?"}
    OK -->|"yes"| TAG["PATCH case:<br/>add tag sentinel-closed"]
    OK -->|"no"| RETRY["Leave untagged,<br/>retry next run"]
```
*Tag only after success, so a failed close is retried automatically.*

---

## 4. Mapping the verdict

| TheHive closing status | Sentinel classification | Reason |
|---|---|---|
| **TruePositive** | TruePositive | SuspiciousActivity |
| **FalsePositive** | FalsePositive | IncorrectAlertLogic |
| Anything else (Indeterminate, Other…) | Undetermined | *(none)* |

The comment carries the TheHive case number, status and the analyst's **summary**, so the Sentinel incident tells the whole story without opening TheHive.

---

## 5. What gets written to Sentinel

```json
{
  "etag": "<from the GET>",
  "properties": {
    "title": "<unchanged>",
    "severity": "<unchanged>",
    "status": "Closed",
    "classification": "TruePositive",
    "classificationReason": "SuspiciousActivity",
    "classificationComment": "Closed from TheHive case #12 (TruePositive): …"
  }
}
```

Same rule as Episode 06: send the current `etag` plus `title`, `severity` and `status`.

---

## 6. The answer, and three facts to remember

**Answer B.** The `sentinel-closed` tag is the "already done" marker.

```mermaid
flowchart LR
    F1["1️⃣ sentinel-N tag<br/>finds the incident"] --- F2["2️⃣ Status maps to<br/>classification"] --- F3["3️⃣ Tag sentinel-closed<br/>only after success"]
```
*Three facts to remember from Episode 08.*

---

## 7. Quick practice (answers below)

**Q1.** An analyst closes a case as **FalsePositive**. What classification does Sentinel get?

**Q2.** Why does the script only request an Azure token when there is work to do?

**Q3.** The PUT fails because the role is missing. What happens on the next run?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **FalsePositive**, reason **IncorrectAlertLogic**.
- **Q2:** Fewer calls and less noise in sign-in logs. Most runs find nothing to do.
- **Q3:** The case was not tagged `sentinel-closed`, so it is picked up again and retried.

</details>

---

## Try it yourself (15 minutes)

1. Paste `thehive_closed_to_sentinel.py` into a Python node on a 1-minute schedule.
2. In TheHive, close the brute-force case as **True Positive** with a short summary.
3. Within a minute, open the Sentinel incident: **Closed**, **True positive**, and your summary in the comment.

---

## What's next

**Episode 09: Shuffle vs Cortex XSOAR.** What maps to what. ▶ [youtu.be/9c0ObkdcCuU](https://youtu.be/9c0ObkdcCuU) · [Read the guide](09-shuffle-vs-xsoar.md)

**Sources:** [Sentinel incidents REST API](https://learn.microsoft.com/rest/api/securityinsights/incidents) · [Close a case in TheHive](https://docs.strangebee.com/thehive/user-guides/analyst-corner/cases/close-a-case/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
