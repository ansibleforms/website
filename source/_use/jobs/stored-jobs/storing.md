---
layout: default
title: Storing and loading
parent: Stored jobs
nav_order: 1
---

# Storing and loading
{: .no_toc }

Save the values of a form, and fill it in with them again
{: .fs-6 .fw-300 }

---

For everyone whose role has `allowStoredJobs`: store a form's values, and load them.

Stored jobs keep the values of a form so you can load them again, instead of filling in the same fields every time.

To store, fill in the form, open the dropdown next to **Submit** and choose **Store**. In the panel that opens, titled **Save** with the form's name, enter a **Name**, an optional **Description** and when it is **Removed** (see [When it is removed](removal.html)), then click **Save**. Password and constant fields are never stored. The dialog of a subform, such as a list's row, has **Load from store** and **Save to store** of its own, and keeps unfinished values without validating them.

To load, select **Load from store** at the top of the form. The panel lists your stored jobs for that form, with their creation and expiry dates; select one to fill in the form with its values. Nothing runs until you submit.

From 7.5.0 a stored job can be shared. It stays yours: the others can load it, and only you, or a user with `showSettings`, can change or delete it. Both sides need a role option:

| Role option | What it allows |
|---|---|
| `allowStoredJobsShare` | Turning on **Share with other users** when storing, or on the stored job's page |
| `allowStoredJobsViewAll` | Seeing the shared ones of other users under **Load from store**, each with its owner's name |

Only admins have them by default. The others only see a stored job of a form they may open, without its password values, and a form with `allowStoredJobSharing: false` turns sharing off for its stored jobs.

From 7.14.0 a stored job keeps no password at any depth: the ones typed in the rows of a list, in a YAML subform or in the dialog of a subform, which were stored up to 7.13, are left out too. Older stored jobs are cleaned at the first start after the upgrade. One whose form cannot be loaded is shown without any values, named in the log and tried again every day and at every start. [Backups](../../production/backups.html) made before, the one taken before the upgrade included, still hold the old values.

Stored jobs are kept in the AnsibleForms database (table `stored_jobs`), with the form name, your user as `<type>/<username>` (for example `local/admin`) and the values as JSON. A name must be unique per user and form; storing a second one with the same name fails with "A saved form with this name already exists."
