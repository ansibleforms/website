---
layout: default
title: Launching a form
nav_order: 1
---

# Launching a form
{: .no_toc }

Find a form, fill it in, and start its job now or later
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For everyone who uses forms: from the forms page to a running job.

---

## Find the form

**Forms**, in the header, shows every form you may run. What you see depends on your [roles](profile/permissions.html), so a colleague may see other forms.

![The forms page](assets/screenshots/dashboard.jpg)

- **Categories**: the menu on the left groups the forms; **All forms** shows them all.
- **Search**: the box above the forms filters them by name.
- **Favourites**: from 7.11.0 the star on a form, or **Favourite** on its page, adds it to your favourites, and **Favourites** then shows only those. They follow you to every browser.
- **Tiles** or **List**: switches how the forms are shown.

A form you expected and do not see is most often a matter of roles: see [A form is missing from the dashboard](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Fill it in

Open the form and fill in its fields. A field may depend on another one: a list can fill itself after you pick a value above it, and a field can appear or disappear as you go.

![A form](assets/screenshots/form.jpg)

- **Required fields** must have a value, and a value that breaks a rule is marked with the reason.
- **Pages**: a [wizard](forms/wizard.html) asks its fields one step at a time.
- **Search**, above the fields, highlights the fields whose name has the text you type; **Enter** goes to the next one.
- **Load from store**, above the fields when your role has it, fills the form with values you [stored](jobs/stored-jobs.html) before.
- **History**, beside **Favourite**, shows how long the form usually takes, how often it succeeds and its last runs, from 7.14.0 (see [Form history](jobs/actions.html#form-history)).
- **Extravars**, when your role has it, previews what the job will receive.
- **A link with values**: `/form/<name>?field=value` opens the form with that field filled in, in place of its default. Join several with `&`, and repeat a field that takes several values: `?env=dev&env=test`.
- **The warnings panel**: an orange triangle above the fields shows that the form has a problem, such as a query that fails or a reference to an unknown field; click it to read them.
- **The debug buttons**, with the [role option](repositories/role-options.html) `showDebugButtons`: the magnifying glass above the fields shows the hidden fields, the one beside a field its expression, and the eye its raw value.

---

## Launch it

**Submit** starts the job. The arrow beside it holds the other choices, each shown when your role allows it:

| Choice | What happens |
|---|---|
| **Submit** | The job starts now |
| **Run later (one-time)** | The job runs once, at the date and time you pick |
| **Schedule (recurring)** | The form runs again and again, on a schedule |
| **Store** | Nothing runs: the values are kept, to load them again later |

The second and third are described on [Schedules](jobs/schedules.html), the last on [Stored jobs](jobs/stored-jobs.html).

---

## After the launch

The job's output appears under the form and follows the job until it ends. You can leave the page: the job goes on, and you find it again under **Jobs**.

- **It waits for an approval**: someone has to agree first, see [Approvals](profile/approvals.html).
- **It runs**: follow its output, or stop it with **Abort**, see [Following a job](jobs/following.html).
- **It ended**: **Close output** goes back to the form with its values. From 7.10.0 the arrow beside the status has a menu to schedule those values, run them later or store them.
- **It failed**: read the output, then [relaunch it](jobs/actions.html#relaunch-a-job) when your role allows it.

What the server checks at a launch, and the other ways to start a job, are described under [Launch a job](jobs/actions.html#launch-a-job).
