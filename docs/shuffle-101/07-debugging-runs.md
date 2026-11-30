# Debugging Shuffle Workflows: Reading Runs

> **Shuffle 101 · Episode 07** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> When no case shows up, read the run. A short method, and the errors you are most likely to meet in this lab.

▶ **Watch:** [youtu.be/au3TkR_2rME](https://youtu.be/au3TkR_2rME) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py), [`csv-to-thehive.md`](../csv-to-thehive.md) (checks per hop)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
flowchart TB
    Q["No TheHive case 🤔"] --> R{"Is there a run<br/>at that time?"}
    R -->|"no"| T["Trigger problem:<br/>schedule off, workflow not saved"]
    R -->|"yes"| N{"Which node<br/>is red?"}
    N -->|"none, all green"| O["Read the output:<br/>processed 0?"]
    N -->|"a node failed"| E["Read its error:<br/>401, 403, 409, timeout"]
```
*Three questions get you to the cause almost every time.*

---

## Start with a question

The Python step fails with `401 Unauthorized` on the very first request to `login.microsoftonline.com`. What is the most likely cause?

- **A.** The TheHive API key is wrong
- **B.** The Azure client secret is wrong or expired, or the tenant/client ID is wrong
- **C.** The incident has no entities
- **D.** OpenSearch is out of memory

Hold your answer.

---

## 1. The everyday analogy: a car's warning lights

You don't take the engine apart when a light comes on. You read which light it is: fuel, oil, battery. In a run, the node colour and the error message are your warning lights.

---

## 2. Reading a run

1. Open the workflow → its **runs** → the run at the time you expected.
2. Look at the **status** of each node: success, failure, skipped.
3. Click a node to see its **result**. For the lab's Python step that is the JSON it printed, or a Python traceback.

A Python step that raises an exception shows the traceback. The line number and the HTTP status in it point straight at the call that failed.

---

## 3. Errors you'll see in this lab

| Symptom | Where | Likely cause | Fix |
|---|---|---|---|
| `401` from `login.microsoftonline.com` | Token request | Wrong tenant, client ID or secret; secret expired | Check values in App authentication; reset the secret |
| `403` from `management.azure.com` | Any Sentinel call | Role missing or not applied yet | Assign **Microsoft Sentinel Responder** on the workspace; wait a few minutes |
| `409` / `412` on incident PUT | Set Active / Close | Stale or missing `etag` | GET the incident right before the PUT |
| `401` from TheHive | Create case | Wrong or revoked API key | New key for the Shuffle user |
| Connection refused / timeout to `:9000` | Create case | TheHive down, or wrong private IP | `docker compose ps` in `soar/thehive`; check the IP |
| `400` on `/incidents` with an odd filter | List incidents | `$filter` was eaten as a Shuffle variable | Build it with `chr(36)` as the code does |
| All green, `"processed": 0` | Output | No **New** incidents, or not tagged `auto-enriched` yet | Check Sentinel; wait for the playbook |

---

## 4. Debug hop by hop

```mermaid
flowchart LR
    H1["Incident exists<br/>in Sentinel?"] --> H2["Status New?"] --> H3["Tagged<br/>auto-enriched?"] --> H4["Shuffle run<br/>at that time?"] --> H5["Case in TheHive<br/>tag sentinel-N?"] --> H6["Incident Active<br/>with comment?"]
```
*Walk left to right. The first "no" is your broken hop.*

[`csv-to-thehive.md`](../csv-to-thehive.md) ends with a check for every one of the 15 hops from CSV to closed case.

---

## 5. Make your own steps easy to debug

- **Print a clear result.** The lab scripts print `{"processed": N, "cases": [...]}` and `{"mirrored": N, ...}` so a green run still tells you what happened.
- **Fail loudly.** `r.raise_for_status()` turns a bad HTTP status into a visible failure instead of silent empty data.
- **Set timeouts.** Every request in the scripts uses `timeout=30`, so a dead host fails in seconds, not hangs.
- **Never print secrets.** Print counts and IDs, not tokens or keys.

---

## 6. The answer, and three facts to remember

**Answer B.** The token call is the very first Azure step. A `401` there is about the app's own credentials, not about Sentinel permissions (that would be `403` later).

```mermaid
flowchart LR
    F1["1️⃣ No run =<br/>trigger problem"] --- F2["2️⃣ 401 = who are you<br/>403 = not allowed"] --- F3["3️⃣ Green can still<br/>mean processed 0"]
```
*Three facts to remember from Episode 07.*

---

## 7. Quick practice (answers below)

**Q1.** What is the difference between a `401` and a `403`?

**Q2.** Everything is green but there is no case. Name two things to check.

**Q3.** Why does the script call `raise_for_status()` after listing incidents?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** `401`: the service doesn't accept who you are (bad or missing credentials). `403`: it knows who you are, but you lack permission.
- **Q2:** Any two of: the output says `processed 0`; the incident isn't **New** any more; it isn't tagged `auto-enriched`; you looked at a run before the incident existed.
- **Q3:** So a failed list call stops the run with a visible error, instead of looking like "no incidents".

</details>

---

## Try it yourself (10 minutes)

1. In App authentication, change one character of the client secret. Wait for the next run and read the `401`.
2. Put it back. Now stop TheHive (`docker compose stop thehive`) and read the connection error.
3. Start TheHive again and confirm the next run creates the case.

---

## What's next

**Episode 08: Close the Loop Back to Sentinel.** Workflow 2 mirrors the analyst's verdict. ▶ [youtu.be/-Glcdm8jkMI](https://youtu.be/-Glcdm8jkMI) · [Read the guide](08-close-the-loop.md)

**Sources:** [Sentinel incidents REST API](https://learn.microsoft.com/rest/api/securityinsights/incidents) · [Shuffle documentation](https://shuffler.io/docs)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
