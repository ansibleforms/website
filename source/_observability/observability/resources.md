---
layout: default
title: Resources
nav_order: 4
---

# Resources
{: .no_toc }

The CPU, memory and disk the server uses
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The cards

The server measures itself every 5 seconds, and the page follows:

| Card | What it shows |
|---|---|
| **CPU** | How much of its cores the server uses, now and over the last 10 minutes |
| **Memory** | The memory in use, now and over the last 10 minutes; the file cache of the system does not count |
| **Disk** | How full the disk of the data folder is, the one that holds [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), and what is free |

A card is marked **High** from 85% and **Very high** from 95%.

---

## What is measured

In a container with a CPU or memory limit of its own, the use is measured against that limit, and without one against the whole machine. With several controller nodes, the page shows the node that answers.
