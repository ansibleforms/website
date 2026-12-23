---
layout: default
title: Scheduling a form
parent: Schedules
nav_order: 1
---

# Scheduling a form
{: .no_toc }

Run a form later, or again and again, from the form itself
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For everyone whose role allows it: the actions beside **Submit**, and what each asks.

---

## The form actions

A form can do more than run right away: the dropdown next to its **Submit** button holds three more actions.

| Action | What it does | Role option |
|---|---|---|
| **Schedule (recurring)** | Creates a schedule that runs the form on a cron expression | `allowScheduledJobs` |
| **Run later (one-time)** | Creates a schedule that runs the form once, at a date and time you pick | `allowPlannedJobs` |
| **Store** | Saves the field values, to load them into the form again later | `allowStoredJobs` |

An action whose role option is off is not shown. The form is validated before any of them, as it is for **Submit**. Both schedule actions create an entry under **Jobs > Scheduled**; **Store** creates an entry on the **Stored jobs** page. The sidebar of the [Jobs](../) page opens them under **Future**, as **Scheduled** and **Stored**. The role options are described in [Role options](../../repositories/role-options.html).

{: .warning }
> Treat `allowScheduledJobs` as an admin-level option. Its schedules are not owned by the user who created them: every user with the option sees and can change all schedules. Such a schedule also runs with admin rights, for any form, whatever the creator's own access. Grant it only to roles you would trust as admins.

{: .note }
> **Run later (one-time)** needs only `allowPlannedJobs`. It plans a run **as the user who picks it**, an admin included: the server checks that the user may run the form, and the job runs as them, owned by them, when its time comes (see [Planned runs](planned-runs.html)).

---

## Schedule a form

Fill in the form, then open the dropdown next to **Submit** and choose one of the schedule actions.

- **Schedule (recurring)** opens **Create schedule**: enter a **Name** and a **Cron expression** (the default, `0 0 * * *`, runs daily at midnight), then select **Create schedule**.
- **Run later (one-time)** opens **Run later**: enter a **Name** and pick the **Run at** date and time, then select **Schedule job**.

The name must be unique across all schedules. The schedule keeps the form's name and a copy of the extravars the form produced at that moment, written as YAML; every run uses that copy, so edit it on the schedule's page to change what the job gets. To time it with a rrule instead, or give it an end, open its page and change its **Schedule** tab.

![Schedules](../../assets/screenshots/schedules.jpg)
