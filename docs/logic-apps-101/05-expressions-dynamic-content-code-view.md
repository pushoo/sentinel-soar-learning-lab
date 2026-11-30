# Logic App Expressions, Dynamic Content & Code View

> **Logic Apps 101 · Episode 05** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Read the `@` signs with confidence: how data flows from one step to the next, and how the designer and code view are the same workflow.

▶ **Watch:** [youtu.be/sCDQZ-auQZE](https://youtu.be/sCDQZ-auQZE) · **Series:** [Logic Apps 101](README.md) · **Lab files:** [`logic-apps/ingest-signins/workflow.json`](../../logic-apps/ingest-signins/workflow.json)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart TB
    D["🖱️ Designer<br/>cards, dynamic content tokens"] <-->|"same workflow"| J["🧾 Code view<br/>JSON, @ expressions"]
    J --> R["▶ Runtime<br/>evaluates each @ at run time"]
```
*Two views of one definition. The runtime only ever reads the JSON.*

---

## Start with a question

In the `Response` action, the body says `"rowsSent": "@length(body('Rows'))"`. What does the caller receive for `rowsSent`?

- **A.** The text `@length(body('Rows'))`
- **B.** The number of objects the `Rows` action produced
- **C.** The size of the CSV in bytes
- **D.** Nothing; expressions only work in the designer

Hold your answer.

---

## 1. Dynamic content vs expressions

| In the designer | What it is | In code view |
|---|---|---|
| A blue **dynamic content** token, like *Body* of `Rows` | A ready-made reference to an earlier step's output | `@body('Rows')` |
| The **fx** expression editor | Functions you write yourself | `@length(body('Rows'))` |

A dynamic content token is just an expression the designer wrote for you.

---

## 2. The everyday analogy: a recipe that says "use the dough from step 2"

A recipe card does not repeat the dough in every step. Step 5 just says *"take the dough from step 2"*. In a Logic App, `body('Rows')` means *"take what the step called Rows produced"*.

```mermaid
flowchart LR
    S2["Step 2: Lines"] -->|"outputs('Lines')"| S3["Step 3: Non_empty_lines"]
    S3 -->|"body('Non_empty_lines')"| S4["Step 4: Rows"]
    S4 -->|"body('Rows')"| S5["Step 5: HTTP"]
    S4 -->|"length(body('Rows'))"| S6["Response"]
```
*Each arrow is an expression that points back at an earlier step by its name.*

---

## 3. The syntax in five rules

1. **A value that starts with `@` is evaluated.** `"@body('Rows')"` returns the array, keeping its type.
2. **`@{ … }` inside text is string interpolation.** `"Sent @{length(body('Rows'))} rows"` returns a string.
3. **Step names use underscores.** "Send to Logs Ingestion API" in the designer is `Send_to_Logs_Ingestion_API` in code.
4. **Functions nest, read them inside out.** `trim(item())` runs first, then `length(…)`, then `greater(…, 0)`.
5. **Single quotes for text inside expressions.** `split(item(), ',')`.

---

## 4. The references you will use most

| Expression | Returns | Lab example |
|---|---|---|
| `triggerBody()` | The trigger's body | The posted CSV |
| `outputs('Step')` | A step's full output | `outputs('Lines')` |
| `body('Step')` | A step's body | `body('Rows')` |
| `item()` | The current item in a loop, Filter or Select | One CSV line |
| `parameters('name')` | A workflow parameter | `parameters('ingestionUrl')` |
| `variables('name')` | A variable | `la-pb-pii-route` tag and note |

And the functions this lab uses:

| Function | Does |
|---|---|
| `string()`, `int()` | Convert type |
| `replace()`, `split()`, `trim()` | Work on text |
| `skip(array, 1)` | Drop the first item (the CSV header) |
| `length()`, `greater()` | Count and compare |
| `decodeUriComponent('%0A')` | A line-feed character, written safely |

---

## 5. Read one real expression

```
@skip(split(replace(string(triggerBody()), decodeUriComponent('%0D'), ''), decodeUriComponent('%0A')), 1)
```

```mermaid
flowchart TB
    A["triggerBody()<br/>the posted CSV"] --> B["string(…)<br/>as text"]
    B --> C["replace(…, CR, '')<br/>remove carriage returns"]
    C --> D["split(…, LF)<br/>one item per line"]
    D --> E["skip(…, 1)<br/>drop the header"]
```
*Inside out, one function at a time.*

---

## 6. Code view: when to use it

| Use code view to… | Example from this lab |
|---|---|
| Paste a whole workflow | Guide 02: paste `workflow.json` → Save |
| Set parameters | `ingestionUrl` with a `defaultValue` |
| See exact step names and `runAfter` | `"runAfter": { "Rows": ["Succeeded"] }` |
| Review in Git | Every workflow in this repo is code view JSON |

`runAfter` is how the order is stored. A step runs after the named step reaches one of the listed statuses (`Succeeded`, `Failed`, `Skipped`, `TimedOut`). Change it to `Failed` and you have an error handler.

---

## 7. The answer, and three facts to remember

**The number of objects `Rows` produced. Answer B.** For the lab CSV that is `58`.

- **A.** A value starting with `@` is evaluated, not sent as text.
- **C.** `length()` of an array counts items, not bytes.
- **D.** Expressions are evaluated by the runtime, from the JSON.

```mermaid
flowchart LR
    F1["1️⃣ Tokens are<br/>expressions"] --- F2["2️⃣ body('Step')<br/>reads an earlier step"] --- F3["3️⃣ Code view is<br/>the real workflow"]
```
*Three facts to remember from Episode 05.*

---

## 8. Quick practice (answers below)

**Q1.** What is the difference between `"@length(body('Rows'))"` and `"Sent @{length(body('Rows'))} rows"`?

**Q2.** What does `item()` refer to inside the `Rows` Select action?

A. The whole CSV · B. The current line · C. The trigger URL · D. The previous run

**Q3.** The designer step is named "Get incident". What do you write to read its body?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** The first returns a **number**. The second returns a **string** with the number inside.
- **Q2: B.** One line from `Non_empty_lines`.
- **Q3:** `body('Get_incident')`. Spaces become underscores.

</details>

---

## Try it yourself (5 minutes)

1. Open `la-ingest-signins` → **Code view**. Find `runAfter` for every action and draw the chain on paper.
2. Back in the designer, open **Response**. Hover the `rowsSent` value and compare it with code view.
3. Change the Response body to `"Sent @{length(body('Rows'))} rows"`, run with payload, look at the output, then undo.

---

## What's next

**Episode 06: Managed Identity.** How the HTTP step signs in without a password. ▶ [youtu.be/nKuM5ibAIxA](https://youtu.be/nKuM5ibAIxA) · [Read the guide](06-managed-identity.md)

**Sources:** [Workflow expression functions reference](https://learn.microsoft.com/azure/logic-apps/workflow-definition-language-functions-reference) · [Workflow Definition Language schema](https://learn.microsoft.com/azure/logic-apps/logic-apps-workflow-definition-language)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
