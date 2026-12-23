---
layout: default
title: The stored jobs page
parent: Stored jobs
nav_order: 2
---

# The stored jobs page
{: .no_toc }

Find, change, open and delete the stored jobs
{: .fs-6 .fw-300 }

---

For everyone whose role has `allowStoredJobs`: the list, and what each row offers.

**Jobs > Stored** lists your stored jobs with their form, user, visibility (**Private** or **Shared**), creation and expiry dates. A user with `showSettings` sees everyone's. What others shared with you is not here: you find it under **Load from store** on its form.

From 7.6.0 `allowStoredJobs` alone opens **Jobs > Stored** and its **New stored job** button, which before also took `showSettings` or `allowScheduledJobs`. Its **Form** list offers the forms your roles open; users with `showSettings` or `allowScheduledJobs` get every form.

From 7.7.0 the list has a sortable **Last used** column, so the stored jobs still in use stand apart from the abandoned ones.

- **Edit** opens the stored job's own page: its **Details** (name, description, form, user, whether it is shared, when it was created and last used, and when it is removed), its **Values**, the stored field values as YAML, which can be changed and saved there, and its **Runs**.
- **Open in form** opens its form with the stored values filled in; nothing runs until you submit.
- **Delete** removes it. You can change and delete your own stored jobs; users with `showSettings` can do so with any.
