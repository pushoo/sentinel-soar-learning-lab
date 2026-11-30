# Logic App Managed Identity: Connections Without Passwords

> **Logic Apps 101 · Episode 06** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Give a Logic App its own identity in Entra ID, grant it one narrow role, and call Azure APIs with no secret stored anywhere.

▶ **Watch:** [youtu.be/nKuM5ibAIxA](https://youtu.be/nKuM5ibAIxA) · **Series:** [Logic Apps 101](README.md) · **Lab files:** guide [02](../02-ingest-logic-app.md) (sections 2.1-2.2b), guide [04](../04-playbooks.md)

> Learning lab. Synthetic data, lab tenant only. Not affiliated with Microsoft.

```mermaid
flowchart LR
    LA["la-ingest-signins<br/>system-assigned identity"] -->|"1. ask for a token<br/>audience monitor.azure.com"| E["Microsoft Entra ID"]
    E -->|"2. token"| LA
    LA -->|"3. POST rows + token"| DCR["dcr-signin-demo<br/>Logs Ingestion API"]
    DCR -->|"4. role check:<br/>Monitoring Metrics Publisher?"| OK(["204 accepted"])
```
*No password in the workflow. Azure hands the Logic App a short-lived token.*

---

## Start with a question

Your ingest Logic App's HTTP step returns **403 Forbidden** when it posts to the Logs Ingestion API. Identity is **On**. What is the most likely fix?

- **A.** Paste a client secret into the HTTP action
- **B.** Assign **Monitoring Metrics Publisher** on the DCR to the Logic App's identity, then wait a few minutes
- **C.** Make the DCR public
- **D.** Switch to the Standard plan

Hold your answer.

---

## 1. What a managed identity is

A **managed identity** is an identity in Microsoft Entra ID that Azure creates and looks after for a resource. The resource can ask for tokens, and you never see or rotate a secret.

| Type | Lifecycle | Use it when |
|---|---|---|
| **System-assigned** | Created with the Logic App, deleted with it | One app, its own permissions. **This lab.** |
| **User-assigned** | A separate resource you attach to one or more apps | Several apps need the same permissions |

---

## 2. The everyday analogy: a staff badge vs a shared key

| Shared key under the mat | Staff badge |
|---|---|
| Anyone who finds it can open the door | Only works for the person it was issued to |
| You must remember to change it | The building manages it |
| Opens every door the key fits | Opens only the doors on your access list |

A client secret pasted into a workflow is the key under the mat. A managed identity with one role assignment is the badge.

---

## 3. Turn it on and grant one role

```mermaid
flowchart TB
    A["1. Logic App → Identity<br/>System assigned: On"] --> B["2. Entra ID creates a<br/>service principal for it"]
    B --> C["3. DCR → Access control (IAM)<br/>Add role assignment"]
    C --> D["4. Role: Monitoring Metrics Publisher<br/>Member: the Logic App identity"]
    D --> E["5. HTTP action → Authentication<br/>Managed identity, audience https://monitor.azure.com"]
```
*Five steps, done once per Logic App.*

The same in the terminal (from guide 02):

```bash
PRINCIPAL=$(az logic workflow show -g rg-soc-lab -n la-ingest-signins --query identity.principalId -o tsv)
DCR_ID=$(az monitor data-collection rule show -g rg-soc-lab -n dcr-signin-demo --query id -o tsv)
az role assignment create --assignee-object-id "$PRINCIPAL" --assignee-principal-type ServicePrincipal \
  --role "Monitoring Metrics Publisher" --scope "$DCR_ID"
```

And in the workflow JSON:

```json
"authentication": {
  "type": "ManagedServiceIdentity",
  "audience": "https://monitor.azure.com"
}
```

---

## 4. Least privilege: scope is the whole point

```mermaid
flowchart TB
    subgraph Wide["❌ Too wide"]
        W1["Contributor on the subscription"]
    end
    subgraph Right["✅ Just enough"]
        R1["Monitoring Metrics Publisher<br/>on dcr-signin-demo only"]
    end
    Wide ~~~ Right
```
*The app can send data through this one rule, and nothing else.*

Every identity in the lab gets the smallest role at the smallest scope:

| Identity | Role | Scope |
|---|---|---|
| `la-ingest-signins` | Monitoring Metrics Publisher | `dcr-signin-demo` |
| `la-ingest-pii` | Monitoring Metrics Publisher | `dcr-pii-findings` |
| Playbooks (`la-pb-…`) | Microsoft Sentinel Responder | `rg-soc-lab` |

---

## 5. Where you still need a secret, and where it goes

Some things cannot use a managed identity:

- **Shuffle** runs outside Azure, so it uses an **app registration** with a client secret ([guide 05](../05-shuffle-thehive.md)). The secret lives in Shuffle's App authentication, never in the workflow or this repo.
- **Third-party APIs** such as AbuseIPDB use an API key. In the playbook, mark that field as **secure input** so it is hidden in run history.

---

## 6. The answer, and three facts to remember

**Assign Monitoring Metrics Publisher on the DCR, then wait. Answer B.** The guide warns that role assignments can take a few minutes to apply, and that a wrong audience also gives `403`.

- **A.** Works around the problem by adding a secret to manage.
- **C.** There is no "public" DCR, and you would not want one.
- **D.** The plan has nothing to do with permissions.

```mermaid
flowchart LR
    F1["1️⃣ Identity On<br/>= no secret"] --- F2["2️⃣ One role,<br/>smallest scope"] --- F3["3️⃣ 403 = missing role,<br/>delay or wrong audience"]
```
*Three facts to remember from Episode 06.*

---

## 7. Quick practice (answers below)

**Q1.** What happens to a system-assigned identity when you delete the Logic App?

A. Nothing · B. It is deleted too · C. It becomes user-assigned · D. It moves to the resource group

**Q2.** Which audience does the HTTP action use to call the Logs Ingestion API?

**Q3.** Why does the Shuffle workflow use an app registration and not a managed identity?

<details>
<summary><b>Show answers</b></summary>

- **Q1: B.** System-assigned identities share the resource's lifecycle.
- **Q2:** `https://monitor.azure.com`
- **Q3:** Shuffle runs on a VM or laptop outside Azure's managed-identity system, so it signs in with a client ID and secret instead.

</details>

---

## Try it yourself (5 minutes)

1. `la-ingest-signins` → **Identity**. Copy the **Object (principal) ID**.
2. `dcr-signin-demo` → **Access control (IAM)** → **Role assignments**. Find that ID.
3. Remove the assignment, post the CSV, and watch the HTTP step fail with `403`. Add it back, wait a few minutes, and post again.

---

## What's next

**Episode 07: Run History.** Debug a failed run and resubmit it. ▶ [youtu.be/A1IUFiYpXes](https://youtu.be/A1IUFiYpXes) · [Read the guide](07-run-history.md)

**Sources:** [Authenticate with managed identities in Logic Apps](https://learn.microsoft.com/azure/logic-apps/authenticate-with-managed-identity) · [Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Microsoft. All data in this lab is synthetic.*
