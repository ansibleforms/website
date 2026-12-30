---
layout: default
title: Resources
nav_order: 7
---

# Resources
{: .no_toc }

The CPU, the memory, the requests and the disk space the server uses
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

From 7.14.0 the resources are four pages, each with the use now and a history of 90 days. In 7.13 they were one page, with the last 10 minutes only. The [period, the chart and the table](./#the-period) work the same on all of them.

---

## Compute

The CPU of the server, measured every 5 seconds. The history keeps it by the hour:

| Card | What it shows |
|---|---|
| **CPU now** | How much of its cores the server uses now, and the part of AnsibleForms itself. Its tooltip has the main thread, the load and since when AnsibleForms runs |
| **Average CPU** | The average of the period |
| **Highest CPU** | The busiest minute of the period |
| **Time above 90%** | How long the CPU was that busy |

The main thread answers every request: when it is near 100%, AnsibleForms is slow however many cores are free.

In the chart, the blue part of a bar is the average and the grey part goes up to the highest. The table has a row for each hour, or for each node when there are several.

---

## Memory

The memory of the server, measured and kept as the CPU is. The file cache of the system does not count as used:

| Card | What it shows |
|---|---|
| **Memory now** | The memory in use, out of the total. Its tooltip has the part of AnsibleForms, its JavaScript heap and the swap |
| **Average memory** | The average of the period |
| **Highest memory** | The minute of the period with the most memory in use |
| **AnsibleForms share** | The part of the server's memory that AnsibleForms takes |

The heap has a limit of its own, and AnsibleForms stops when it is full. The chart and the table are those of **Compute**.

---

## Network

The HTTP requests the server gets and makes. The database, LDAP and mail over SMTP are no HTTP, so they do not count:

| Card | What it shows |
|---|---|
| **Incoming requests** | The requests AnsibleForms gets, such as from a browser or a script, and how many a minute now |
| **Outgoing requests** | Those AnsibleForms makes, such as to a runner, a secret store or a notification channel |
| **Failed requests** | Incoming ones the server answered with an error of its own (500 and above), and outgoing ones refused (400 and above) or without an answer |
| **Average response** | How long the server took to answer an incoming request, and the slowest one |

The table has a row for each hour and path, or host for an outgoing request, with its requests, the failed ones and the average time. Ids in a path show as `:id`, and the query of an address is never kept. The table holds the last 5000 rows of the period.

---

## Storage

The disk of the data folder, the one that holds [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), and the size of each persistent folder:

| Card | What it shows |
|---|---|
| **Total disk space** | The size of the disk |
| **Used space** | What is in use on it, by anything |
| **Free space** | What is left |
| **All folders** | What the persistent folders take together |

The chart shows how full the disk was each day, and a click on a day shows the cards and the folders of that day. Each card is compared with the last day measured before.

The table has a row for each folder, with its size, its share of the disk, its files and when one last changed. The folders are measured again when you open the page, every 5 minutes at most, and with **Refresh**.

---

## What is measured

In a container with a CPU or memory limit of its own, the use is measured against that limit, and without one against the whole machine. CPU, memory and disk are marked **High** from 85% and **Very high** from 95%.

With several controller nodes, what is said of now is about the node that answers. The history of **Compute**, **Memory** and **Network** has every node.
