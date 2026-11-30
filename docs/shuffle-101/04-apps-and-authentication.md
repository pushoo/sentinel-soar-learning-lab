# Shuffle Apps & Authentication: Keep Secrets Out of Workflows

> **Shuffle 101 · Episode 04** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> Create the two credentials Shuffle needs (one for Azure, one for TheHive), give each the smallest role, and store them where a workflow export can't leak them.

▶ **Watch:** [youtu.be/9jWX_MorsbU](https://youtu.be/9jWX_MorsbU) · **Series:** [Shuffle 101](README.md) · **Lab files:** guide [05](../05-shuffle-thehive.md) (section 5.2), [`soar/api/`](../../soar/api/)

> Learning lab. Never commit secrets. Rotate anything that appeared on screen.

```mermaid
flowchart TB
    subgraph Secrets["🔐 Stored in Shuffle, outside the workflow"]
        direction LR
        AZ["Azure app registration<br/>tenant, client ID, secret"] ~~~ TH["TheHive API key"]
    end
    Secrets --> WF["Workflow refers to them by name<br/>$client_secret, $thehive_api_key"]
    WF --> API1["Sentinel REST API"]
    WF --> API2["TheHive REST API"]
```
*The workflow knows the names of the secrets, never the values.*

---

## Start with a question

You export your Shuffle workflow to share it on GitHub. Which setup keeps the Azure client secret out of the export?

- **A.** Type the secret into the HTTP node's header field
- **B.** Store it in Shuffle's App authentication or a workflow variable, and reference it by name
- **C.** Put it in the workflow description
- **D.** Base64-encode it in the Python code

Hold your answer.

---

## 1. Two identities, two scopes

| Credential | Created in | Role / scope | Used for |
|---|---|---|---|
| App registration `shuffle-sentinel-lab` | Microsoft Entra ID | **Microsoft Sentinel Responder** on `law-soc-lab` | List incidents, read entities, comment, update status |
| TheHive API key | TheHive, for a user in `SOC-Lab` | That user's profile in the organisation | Create cases and observables, read and tag cases |

Shuffle runs outside Azure, so it cannot use a managed identity (Logic Apps 101, Episode 06). An app registration with a secret is the next best thing, with the narrowest role.

---

## 2. The everyday analogy: a hotel safe

You don't write your passport number on the room door. You lock it in the safe and remember **which safe**. Workflows should say *"use the secret called client_secret"*, and Shuffle opens the safe at run time.

---

## 3. Create the Azure credential

```bash
APP_ID=$(az ad app create --display-name shuffle-sentinel-lab --query appId -o tsv)
az ad sp create --id "$APP_ID"
az ad app credential reset --id "$APP_ID" --display-name shuffle-lab --years 1   # copy the password once; never commit it
WS_ID=$(az monitor log-analytics workspace show -g rg-soc-lab -n law-soc-lab --query id -o tsv)
az role assignment create --assignee "$APP_ID" --role "Microsoft Sentinel Responder" --scope "$WS_ID"
```

```mermaid
sequenceDiagram
    autonumber
    participant SH as Shuffle
    participant E as Entra ID
    participant S as Sentinel API
    SH->>E: client_credentials with client ID + secret
    E-->>SH: access token, scope management.azure.com
    SH->>S: GET incidents with Bearer token
    S-->>SH: incidents, if the Responder role allows
```
*Client-credentials flow, as in step 1 of [`sentinel.http`](../../soar/api/sentinel.http).*

---

## 4. Create the TheHive credential

1. In TheHive, create organisation `SOC-Lab` and a user for Shuffle (TheHive 101, Episode 02).
2. On that user, **create an API key** and copy it once.
3. Store it in Shuffle as `thehive_api_key`.

Calls then send `Authorization: Bearer <key>`, exactly like [`thehive.http`](../../soar/api/thehive.http).

---

## 5. How the lab code references them

Both Python steps start like this:

```python
TENANT = "<tenant-id>"
CLIENT = "<client-id>"
SECRET = "$client_secret"        # filled in by Shuffle at run time
HIVE_KEY = "$thehive_api_key"    # filled in by Shuffle at run time
D = chr(36)  # dollar sign, so Shuffle does not treat OData options as variables
```

Shuffle replaces `$name` with the stored value before the step runs. That is also why the code builds `$filter` and `$top` with `chr(36)`: a literal `$filter` would be read as a Shuffle variable called *filter*.

---

## 6. Rules for secrets in this lab

```mermaid
flowchart LR
    R1["Store in Shuffle,<br/>not in fields"] --> R2["Smallest role,<br/>smallest scope"] --> R3["Expire in 1 year<br/>or less"] --> R4["Rotate if shown<br/>on screen"]
```

The repo's `.gitignore` already ignores `.env` files, and the `.http` templates contain only placeholders like `<thehive-api-key-never-commit>`.

---

## 7. The answer, and three facts to remember

**Store it in Shuffle and reference it by name. Answer B.**

- **A** and **C** save the secret into the workflow, so it leaves with every export.
- **D.** Base64 is encoding, not encryption. Anyone can decode it.

```mermaid
flowchart LR
    F1["1️⃣ Secrets by name,<br/>never by value"] --- F2["2️⃣ Sentinel Responder<br/>on the workspace only"] --- F3["3️⃣ chr(36) keeps<br/>OData dollar signs safe"]
```
*Three facts to remember from Episode 04.*

---

## 8. Quick practice (answers below)

**Q1.** Which Azure role does the Shuffle app registration get, and on what scope?

**Q2.** Why can't Shuffle use a managed identity here?

**Q3.** What would happen if the Python code contained a literal `$filter`?

<details>
<summary><b>Show answers</b></summary>

- **Q1:** **Microsoft Sentinel Responder** on the workspace `law-soc-lab`.
- **Q2:** Managed identities belong to Azure resources. Shuffle runs on a VM or laptop as its own software, so it signs in as an app.
- **Q3:** Shuffle would try to replace it with a variable called *filter*, breaking the API query.

</details>

---

## Try it yourself (10 minutes)

1. Run the `az` commands above and store the secret in Shuffle.
2. Test the token request from [`sentinel.http`](../../soar/api/sentinel.http) step 1 in VS Code REST Client.
3. Set a calendar reminder to rotate the secret before it expires, or delete the app when you finish (guide 06).

---

## What's next

**Episode 05: Workflow Building Blocks.** Triggers, actions and conditions. ▶ [youtu.be/NFdrzq62U2I](https://youtu.be/NFdrzq62U2I) · [Read the guide](05-workflow-building-blocks.md)

**Sources:** [Microsoft identity platform client credentials flow](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-client-creds-grant-flow) · [Microsoft Sentinel roles](https://learn.microsoft.com/azure/sentinel/roles) · [Shuffle app authentication docs](https://shuffler.io/docs/apps)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
