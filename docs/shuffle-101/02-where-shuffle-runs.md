# Where Shuffle Runs: Docker, Ports & Locking It Down

> **Shuffle 101 · Episode 02** of the free SOAR deep-dive series on the CISSP Coffee Shot channel.
> What the Shuffle containers do, which ports they open, how much memory they need, and how to keep the UI off the public internet.

▶ **Watch:** [youtu.be/oA4Yeb_RwYk](https://youtu.be/oA4Yeb_RwYk) · **Series:** [Shuffle 101](README.md) · **Lab files:** [`soar/install-shuffle.sh`](../../soar/install-shuffle.sh), [`soar/shuffle/docker-compose.override.yml`](../../soar/shuffle/docker-compose.override.yml), guide [00](../00-prerequisites.md)

> Learning lab. Lock the web UI to your own IP. Never expose it to the internet.

```mermaid
flowchart TB
    You["💻 Your browser<br/>(your IP only)"] -->|"3443 HTTPS / 3001 HTTP"| FE["frontend"]
    FE --> BE["backend"]
    BE --> OS[("opensearch<br/>data")]
    BE --> OR["orborus<br/>schedules runs"]
    OR --> WK["worker<br/>runs a workflow"]
    WK --> APPS["app containers<br/>HTTP, TheHive, Python…"]
```
*One Docker host. Only the frontend port should be reachable, and only by you.*

---

## Start with a question

You start Shuffle on a cloud VM and open port 3443 to `0.0.0.0/0` "just to test". You plan to create the admin account tomorrow. What is the risk?

- **A.** None; Shuffle has a default password
- **B.** Anyone who finds the page first can create the admin account
- **C.** OpenSearch will run out of memory
- **D.** The VM will be billed twice

Hold your answer.

---

## 1. The containers

| Container | Job |
|---|---|
| **frontend** | The web UI you log into |
| **backend** | API, users, workflows, app definitions |
| **opensearch** | Stores workflows, runs and results. The heavy one. |
| **orborus** | Picks up work and starts workers in an environment |
| **worker** | Executes one workflow run, starting app containers as needed |
| **apps** | One container per app version, started on demand |

---

## 2. The everyday analogy: a food truck

The **frontend** is the service window. The **backend** is the person taking orders. **Opensearch** is the order book. **Orborus** is the shift manager handing tickets to cooks. **Workers** are the cooks, and **apps** are the specialised tools they pull out. You only want customers at the window, never inside the truck.

---

## 3. Install in this lab

```bash
bash soar/install-docker-ubuntu.sh   # Ubuntu VM only
bash soar/install-shuffle.sh
```

```mermaid
flowchart TB
    A["Clone Shuffle upstream<br/>into soar/vendor/"] --> B["mkdir shuffle-database<br/>chown 1000:1000 on Linux"]
    B --> C["sysctl vm.max_map_count=262144<br/>needed by OpenSearch"]
    C --> D["Copy docker-compose.override.yml<br/>memory caps"]
    D --> E["docker compose up -d"]
    E --> F["Open https://host:3443<br/>create admin NOW"]
```
*What `install-shuffle.sh` does, in order.*

The override file caps OpenSearch so it fits beside TheHive:

```yaml
services:
  opensearch:
    environment:
      - OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g
    mem_limit: 2g
```

---

## 4. Sizing: where to run it

| Your machine | Recommendation (guide 00) |
|---|---|
| 16 GB RAM or more | Shuffle and TheHive locally (Docker Desktop or Colima) |
| 8 GB RAM | A free cloud VM, or Shuffle only locally |
| No spare machine | Oracle Cloud Always Free ARM VM; check Shuffle's current ARM support first |

Rough lab sizing with caps: **Shuffle ~3-4 GB, TheHive ~3-4 GB**. First start can take a few minutes while OpenSearch initialises.

---

## 5. Locking it down

```mermaid
flowchart LR
    I["🌍 Internet"] -.->|"blocked"| FW{"Firewall / NSG /<br/>security list"}
    Y["💻 Your IP"] -->|"22, 3443, 9000"| FW
    FW --> VM["Docker host"]
    VM -->|"private IP, :9000"| TH["TheHive"]
```
*Allow your IP only. Shuffle reaches TheHive over the private network.*

- Allow **22, 3443 and 9000 from your own IP only** (guide 00, Option A).
- **Create the admin account immediately** after the first start.
- Shuffle talks to TheHive on the VM's **private IP** (`http://<vm-private-ip>:9000` in the scripts), not over the internet.
- Stop the VM between sessions; `docker compose down -v` when you're done (guide 06).

---

## 6. The answer, and three facts to remember

**Anyone who reaches the page first can create the admin account. Answer B.** Create it right away, and never open the port to the world.

```mermaid
flowchart LR
    F1["1️⃣ OpenSearch is<br/>the memory hog"] --- F2["2️⃣ 3443 / 3001,<br/>your IP only"] --- F3["3️⃣ Create admin<br/>on first visit"]
```
*Three facts to remember from Episode 02.*

---

## 7. Quick practice (answers below)

**Q1.** Which container actually executes a workflow run?

A. frontend · B. backend · C. worker · D. opensearch

**Q2.** Why does the install script set `vm.max_map_count`?

**Q3.** How does Shuffle reach TheHive in this lab?

<details>
<summary><b>Show answers</b></summary>

- **Q1: C.** Orborus starts it; the worker runs it.
- **Q2:** OpenSearch needs a higher memory-map limit on Linux.
- **Q3:** Over the VM's private IP on port 9000, not the public internet.

</details>

---

## Try it yourself (10 minutes)

1. Run `bash scripts/check-prereqs.sh` to see how much RAM you have.
2. Install Shuffle, then run `docker compose ps` in `soar/vendor/Shuffle` and match each container to section 1.
3. Run `docker stats --no-stream` and find the biggest memory user.

---

## What's next

**Episode 03: A Tour of Shuffle.** Workflows, apps and runs in the UI. ▶ [youtu.be/VYMlvE5P8Hg](https://youtu.be/VYMlvE5P8Hg) · [Read the guide](03-tour-of-shuffle.md)

**Sources:** [Shuffle on GitHub](https://github.com/Shuffle/Shuffle) · [Shuffle configuration docs](https://shuffler.io/docs/configuration)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
