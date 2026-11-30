# Shuffle 101

> Nine short episodes on Shuffle, the open-source SOAR that moves incidents from Microsoft Sentinel into TheHive and brings the analyst's verdict back. Each page has an exam-style question, diagrams, the real lab code, practice questions and a hands-on step.

```mermaid
flowchart LR
    E1["01 What is SOAR"] --> E2["02 Where it runs"] --> E3["03 Tour"] --> E4["04 Apps & auth"] --> E5["05 Building blocks"]
    E5 --> E6["06 Sentinel → TheHive"] --> E7["07 Debugging"] --> E8["08 Close the loop"] --> E9["09 vs XSOAR"]
```

| # | Guide | Video |
|---|---|---|
| 01 | [What Is SOAR? Shuffle Open-Source SOAR Explained](01-what-is-soar-shuffle.md) | [▶](https://youtu.be/1i_kBLCBN74) |
| 02 | [Where Shuffle Runs: Docker, Ports & Locking It Down](02-where-shuffle-runs.md) | [▶](https://youtu.be/oA4Yeb_RwYk) |
| 03 | [A Tour of Shuffle: Workflows, Apps & Runs](03-tour-of-shuffle.md) | [▶](https://youtu.be/VYMlvE5P8Hg) |
| 04 | [Shuffle Apps & Authentication: Keep Secrets Out of Workflows](04-apps-and-authentication.md) | [▶](https://youtu.be/9jWX_MorsbU) |
| 05 | [Shuffle Workflow Building Blocks: Triggers, Actions, Conditions](05-workflow-building-blocks.md) | [▶](https://youtu.be/NFdrzq62U2I) |
| 06 | [Shuffle Workflow: Microsoft Sentinel to TheHive](06-sentinel-to-thehive.md) | [▶](https://youtu.be/ZhFhudBeHYw) |
| 07 | [Debugging Shuffle Workflows: Reading Runs](07-debugging-runs.md) | [▶](https://youtu.be/au3TkR_2rME) |
| 08 | [Shuffle Workflow: Close the Loop Back to Microsoft Sentinel](08-close-the-loop.md) | [▶](https://youtu.be/-Glcdm8jkMI) |
| 09 | [Shuffle vs Cortex XSOAR: What Maps to What](09-shuffle-vs-xsoar.md) | [▶](https://youtu.be/9c0ObkdcCuU) |

**Lab files:** [`soar/shuffle/`](../../soar/shuffle/), [`soar/api/`](../../soar/api/), guide [05](../05-shuffle-thehive.md)

**Series:** [Sentinel 101](../sentinel-101/README.md) → [Logic Apps 101](../logic-apps-101/README.md) → **Shuffle 101** → [TheHive 101](../thehive-101/README.md)

---

*Independent learning project for the CISSP Coffee Shot channel. Not affiliated with or endorsed by Shuffle, StrangeBee or Microsoft. All data in this lab is synthetic.*
