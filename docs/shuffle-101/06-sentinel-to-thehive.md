# Shuffle Workflow: Microsoft Sentinel to TheHive

> **Shuffle 101 · Episode 06** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Follow one brute-force incident out of Sentinel and into a TheHive case, with every field mapped and no duplicates.

▶ **Watch:** [youtu.be/ZhFhudBeHYw](https://youtu.be/ZhFhudBeHYw) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`sentinel_to_thehive.py`](../../soar/shuffle/sentinel_to_thehive.py), [`sentinel.http`](../../soar/api/sentinel.http), [`thehive.http`](../../soar/api/thehive.http), [`csv-to-thehive.md`](../csv-to-thehive.md)

> Learning lab. Synthetic data, lab tenant only.

```mermaid
sequenceDiagram
    autonumber
    participant SH as Shuffle (every minute)
    participant E as Entra ID
    participant S as Sentinel API
    participant H as TheHive API
    SH->>E: token (client credentials)
    SH->>S: GET incidents, status New, top 5
    loop each incident
        SH->>H: POST /api/v1/case
        SH->>S: POST incidents/{id}/entities
        SH->>H: POST case/{id}/observable (ip, mail, hostname)
        SH->>S: PUT comment "TheHive case #N opened"
        SH->>S: GET incident (etag) then PUT status Active
    end
```
*Workflow 1 in one picture. Every arrow is one REST call from the Python step.*

---

## Start with a question

Shuffle has just created TheHive case #12 for Sentinel incident #7. One minute later the schedule runs again. What stops it from creating a second case for incident #7?

- **A.** TheHive refuses duplicate titles
- **B.** Shuffle set incident #7 to **Active**, and it only lists incidents with status **New**
- **C.** Sentinel deletes the incident after one read
- **D.** Nothing; you get a duplicate

Hold your answer.

---

## 1. The everyday analogy: a mail room

The mail room checks the inbox every minute (**schedule**), opens each new letter, files it in the right folder (**case**), staples on the attachments (**observables**), and stamps the envelope *"filed"* (**status Active**) so nobody files it twice.

---

## 2. Step by step through the code

| # | Code step | API call |
|---|---|---|
| 1 | Get a token | `POST login.microsoftonline.com/<tenant>/oauth2/v2.0/token` |
| 2 | List incidents still **New**, newest first, top 5 | `GET …/incidents?$filter=properties/status eq 'New'` |
| 3 | Create the case | `POST /api/v1/case` |
| 4 | Entities become observables | `POST …/incidents/{id}/entities`, then `POST /api/v1/case/{id}/observable` |
| 5 | Comment on the incident | `PUT …/comments/<new-guid>` |
| 6 | Set status Active | `GET` for the **etag**, then `PUT` the incident |

The script prints one line at the end, which is what you read in the run:

```json
{"processed": 1, "cases": [{"sentinel": 7, "thehive_case": 12, "title": "Brute force then success …"}]}
```

---

## 3. Field mapping

```mermaid
flowchart LR
    s1["Sentinel: title"] --> h1["TheHive: title"]
    s2["Sentinel: severity"] --> h2["TheHive: severity 1-4"]
    s3["Sentinel: incidentNumber"] --> h3["TheHive: tags sentinel, sentinel-N"]
    s4["Sentinel: IP / Account / Host entities"] --> h4["TheHive: observables ip / mail / hostname"]
    s5["Sentinel: incidentUrl"] --> h5["TheHive: link in description"]
    classDef sen fill:#deecf9,stroke:#0078d4,color:#000;
    classDef hive fill:#fff4ce,stroke:#c19c00,color:#000;
    class s1,s2,s3,s4,s5 sen;
    class h1,h2,h3,h4,h5 hive;
```
*The `sentinel-N` tag is the thread that ties the two records together.*

| Sentinel severity | TheHive severity |
|---|---|
| Informational / Low | 1 (Low) |
| Medium | 2 (Medium) |
| High | 3 (High) |
| High from the PII override | 4 (Critical) |

PII incidents also get the **"PII Exposure"** case template, which adds the validate, contain, notify, review and close tasks.

---

## 4. Two API details that trip people up

1. **Updating an incident needs the current `etag`.** Sentinel uses it to stop two writers overwriting each other. Always `GET` right before `PUT`, and send `title`, `severity` and `status` with it.
2. **Only user labels go back.** The PUT keeps labels where `labelType` is `User`, so automatic labels are not written back as if a person added them.

---

## 5. Why only `auto-enriched` incidents?

The guide's design filters on the `auto-enriched` tag that the automation rules add. That way Shuffle only picks up incidents the playbook has already enriched (Logic Apps 101, Episode 08), so the case starts with the higher severity and comments.

---

## 6. The answer, and three facts to remember

**Answer B.** The status change is the de-duplication.

```mermaid
flowchart LR
    F1["1️⃣ New → case,<br/>then Active"] --- F2["2️⃣ GET etag<br/>before every PUT"] --- F3["3️⃣ sentinel-N tag<br/>links both records"]
```
*Three facts to remember from Episode 06.*

---

## 7. Quick practice (answers below)

**Q1.** Which Sentinel entity kind becomes a `mail` observable?

**Q2.** A PUT to the incident returns a conflict error. What did the code forget?

**Q3.** Which TheHive severity does a PII override incident get?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Account** (accountName + @ + upnSuffix). Without a suffix it becomes `other`.
- **Q2:** A fresh `etag` from a GET just before the PUT.
- **Q3:** **4 (Critical).**

</details>

---

## Try it yourself (15 minutes)

1. Paste `sentinel_to_thehive.py` into a Python node, fill in the placeholders, and set the trigger to every minute.
2. Post `signins.csv` and wait for the incident and playbook ([Sentinel 101, Episodes 05](../sentinel-101/05-first-detection-rule.md) and [08](../sentinel-101/08-first-playbook.md)).
3. Within 1-2 minutes, find the TheHive case with tag `sentinel-<N>` and the comment on the Sentinel incident.

---

## What's next

**Episode 07: Debugging Shuffle Workflows.** Read runs when it doesn't work. ▶ [youtu.be/au3TkR_2rME](https://youtu.be/au3TkR_2rME) · [Read the guide](07-debugging-runs.md)

**Sources:** [Sentinel incidents REST API](https://learn.microsoft.com/rest/api/securityinsights/incidents) · [TheHive API docs](https://docs.strangebee.com/thehive/api-docs/)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
