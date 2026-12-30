---
layout: default
title: Connections
nav_order: 8
---

# Connections
{: .no_toc }

Whether the repositories, the runners, the builders and the notifications work
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

From 7.14.0 the Connections pages show what became of the systems set up under **Settings > Connections**. The [period, the chart and the table](./#the-period) work the same on all of them.

---

## Repositories

Every pull and push of the [repositories](../repositories/). A clone and a reset count as pulls:

| Card | What it shows |
|---|---|
| **Pulls** | The pulls, those that failed included |
| **Pushes** | The pushes, those that failed included |
| **Failed** | The pulls and pushes that failed |
| **Average time** | How long the successful ones took |

The table has a row for each one: the repository, who or what started it, how long it took, whether it succeeded and, when it failed, the error of git. What starts one is a user, a schedule, a workflow, the start of the server or a change of the settings. One whose node stopped halfway shows as **Interrupted**.

The cards and the chart count every pull and push, and the table lists the last 1000. The history starts with 7.14.0 and is kept for 90 days.

---

## Runners

Whether the runners keep up, or need more slots:

| Card | What it shows |
|---|---|
| **Running now** | The jobs running out of the slots of all runners, those waiting for a slot, and how many runners are connected. It is marked **Disconnected** when one is not, and **Full** when no slot is left |
| **Most at once** | The most jobs that ran at the same time in the period, and the average |
| **Finished jobs** | The jobs that ended, and how many of them failed |
| **Time with jobs waiting** | How long at least one job waited for a slot |

The chart shows the finished jobs by how they ended. The table has a row for each hour and runner, with the same figures and the time the runner was disconnected.

When jobs often wait, give the runners more slots or add a runner. AWX, Jenkins and the other external products have a queue of their own that AnsibleForms does not see: their jobs all count as running.

The history starts with 7.14.0 and is kept for 90 days. The finished jobs are read from the jobs, so the days before show those too.

---

## Builders

The same page for the [builders](../rte/builder.html), about the images they build: the cards, the chart, the table and the history are those of **Runners**.

---

## Notifications

The notifications AnsibleForms sent through the [channels](../notification-channels.html), and those it did not:

| Card | What it shows |
|---|---|
| **Notifications** | All of them, one for each channel |
| **Success rate** | The share that was sent, out of those sent or failed |
| **Failed** | Those that could not be sent |
| **Skipped** | Those not tried, as when the channel is turned off or there is no mail server |

The table has a row for each one: the channel and its type, what it was about, the form, the recipients of a mail, the outcome and the reason. The job's number opens the job. The message itself is not kept.

The history starts with 7.14.0 and is kept for 90 days.
