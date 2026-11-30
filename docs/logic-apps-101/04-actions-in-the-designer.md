# Logic App Actions in the Designer: Compose, Filter, Select, HTTP

> **Logic Apps 101 · Episode 04** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Four actions turn a raw CSV into rows in Microsoft Sentinel. Learn what each one does and when to reach for it.

▶ **Watch:** [youtu.be/KMZSv3dlmFU](https://youtu.be/KMZSv3dlmFU) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`logic-apps/ingest-signins/workflow.json`](../../logic-apps/ingest-signins/workflow.json), guide [02](../02-ingest-logic-app.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    IN["CSV text"] --> C["Compose<br/>shape one value"] --> F["Filter array<br/>keep some items"] --> S["Select<br/>reshape every item"] --> H["HTTP<br/>send it somewhere"]
    classDef a fill:#deecf9,stroke:#0078d4,color:#000;
    class C,F,S,H a;
```
*Text in, an array of clean JSON rows out, posted to an API.*

---

## Start with a question

You have an array of 60 CSV lines. Some are blank. You need to drop the blank ones **without** changing the others. Which action do you use?

- **A.** Compose
- **B.** Filter array
- **C.** Select
- **D.** Response

Hold your answer.

---

## 1. The four workhorses

| Action | In code view | Input → output | Lab step |
|---|---|---|---|
| **Compose** | `"type": "Compose"` | Any value → one value | `Lines`: split the CSV into lines, skip the header |
| **Filter array** | `"type": "Query"` | Array → **shorter** array | `Non_empty_lines`: drop empty lines |
| **Select** | `"type": "Select"` | Array → array of the **same length**, new shape | `Rows`: each line becomes a JSON object |
| **HTTP** | `"type": "Http"` | Request → status, headers, body | `Send_to_Logs_Ingestion_API` |

Plus **Response** (`"type": "Response"`) to answer the caller of a Request trigger.

---

## 2. The everyday analogy: a sandwich line

| Sandwich line | Action |
|---|---|
| Slice the loaf into pieces | **Compose** (split) |
| Throw away the crusts | **Filter array** |
| Put the same fillings on every slice | **Select** |
| Hand the tray to the delivery driver | **HTTP** |

Filter changes **how many**. Select changes **what each one looks like**. Mixing these two up is the most common beginner mistake.

---

## 3. Step by step through the lab workflow

```mermaid
flowchart TB
    T(["When_a_CSV_is_posted"]) --> L
    L["<b>Lines</b> · Compose<br/>remove CR, split on LF, skip header"] --> N
    N["<b>Non_empty_lines</b> · Filter array<br/>where length of trim item is above 0"] --> R
    R["<b>Rows</b> · Select<br/>column 0 → TimeGenerated … column 7 → UserAgent"] --> H
    H["<b>Send_to_Logs_Ingestion_API</b> · HTTP POST<br/>body = Rows, auth = managed identity"] --> RE
    RE(["<b>Response</b> · 202<br/>rowsSent, table"])
```
*`la-ingest-signins`: one trigger, five actions, each feeding the next.*

### Compose: `Lines`

```
@skip(split(replace(string(triggerBody()), decodeUriComponent('%0D'), ''), decodeUriComponent('%0A')), 1)
```

Read it inside out: turn the body into text → remove carriage returns → split on line feeds → **skip** the first item (the header row).

### Filter array: `Non_empty_lines`

```json
"from":  "@outputs('Lines')",
"where": "@greater(length(trim(item())), 0)"
```

`item()` is "the current line". Keep it only if it still has characters after trimming spaces.

### Select: `Rows`

```json
"from": "@body('Non_empty_lines')",
"select": {
  "TimeGenerated":     "@split(item(), ',')[0]",
  "UserPrincipalName": "@split(item(), ',')[1]",
  "IPAddress":         "@split(item(), ',')[2]",
  "ResultType":        "@int(split(item(), ',')[4])"
}
```

The left side is the column name the table expects. The right side splits the line on commas and picks a position. `int()` turns `ResultType` into a number so it matches the table's type.

### HTTP: `Send_to_Logs_Ingestion_API`

| Field | Value |
|---|---|
| Method | `POST` |
| URI | `@parameters('ingestionUrl')` (DCR endpoint + stream `Custom-SignInDemo_CL`) |
| Body | `@body('Rows')` |
| Authentication | Managed identity, audience `https://monitor.azure.com` |

---

## 4. Other actions you will meet in playbooks

```mermaid
flowchart TB
    subgraph Control["Control"]
        direction LR
        C1["Condition<br/>if / else"] ~~~ C2["Switch<br/>by value"] ~~~ C3["For each<br/>loop"]
    end
    subgraph Data["Data"]
        direction LR
        D1["Parse JSON"] ~~~ D2["Initialize / Set variable"] ~~~ D3["Join, Create CSV table"]
    end
    Control ~~~ Data
```
*`la-pb-pii-route` uses Initialize variable and a Switch on incident severity.*

---

## 5. The answer, and three facts to remember

**Filter array. Answer B.** It returns only the items that match, unchanged.

- **A.** Compose works on one value; it has no "where".
- **C.** Select always returns the same number of items.
- **D.** Response only replies to the caller.

```mermaid
flowchart LR
    F1["1️⃣ Filter changes<br/>how many"] --- F2["2️⃣ Select changes<br/>the shape"] --- F3["3️⃣ HTTP + managed identity<br/>calls any Azure API"]
```
*Three facts to remember from Episode 04.*

---

## 6. Quick practice (answers below)

**Q1.** 58 lines go into `Rows`. How many objects come out?

A. Fewer than 58 · B. Exactly 58 · C. More than 58 · D. Depends on the header

**Q2.** In code view, what type is a Filter array action?

A. `Filter` · B. `Where` · C. `Query` · D. `Select`

**Q3.** The HTTP step returns `400`. What is the most likely cause, according to the lab's troubleshooting table?

<details>
<summary><b>Show answers</b></summary>

- **Q1: B.** Select is one-in, one-out.
- **Q2: C.** The designer says "Filter array"; the JSON says `Query`.
- **Q3:** Column names or types don't match the table. Check the DCR's stream declaration.

</details>

---

## Try it yourself (5 minutes)

1. Open the last run of `la-ingest-signins`.
2. Click **Lines** and count the outputs. Then **Non_empty_lines**. Then **Rows**. Which counts match?
3. In the designer, add a temporary **Compose** after `Rows` with `length(body('Rows'))`. Run it, check the number, then delete it.

---

## What's next

**Episode 05: Expressions, Dynamic Content & Code View.** What all those `@` signs mean. ▶ [youtu.be/sCDQZ-auQZE](https://youtu.be/sCDQZ-auQZE) · [Read the guide](05-expressions-dynamic-content-code-view.md)

**Sources:** [Data operations in Logic Apps](https://learn.microsoft.com/azure/logic-apps/logic-apps-perform-data-operations) · [HTTP action](https://learn.microsoft.com/azure/connectors/connectors-native-http)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
