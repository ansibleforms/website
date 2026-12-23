---
layout: default
title: Announcements
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
---

# Announcements
{: .no_toc }

Messages under the header for everyone, such as a maintenance window, each from its start to its end
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: tell every user about a maintenance window or an incident, under **Settings > Appearance > Announcements**.

The page needs the `showSettings` or the `showAppearanceSettings` role option. From 7.3.0 it is one list, and each announcement has its own page and Enabled switch.

---

## Where they show

Announcements show as a line under the header of every page, for every signed-in user, each in the colour of its type.

Several enabled ones can show at once, the latest first. The sign-in page and a form embedded in another site show none.

Each one has a close button. A closed announcement stays closed in that browser tab until the tab is closed, or until its message or its end date changes. A saved announcement reaches every open browser at once; one that reaches its start or its end date shows or hides there within a minute.

---

## Adding one

**Add announcement** opens a wizard in two steps. **Message** asks what it says:

| Field | Meaning |
|---|---|
| **Message** | The text, at most 500 characters. Required. |
| **Type** | Its colour and icon: blue for Info (the default), amber for Warning, red for Danger |

**When** asks when it shows:

| Field | Meaning |
|---|---|
| **Start date** | It shows from this moment. Leave it empty to show it at once. |
| **End date** | At this moment it hides and is deleted. Leave it empty to keep it until you delete it. |

The end date must come after the start date, and lie in the future.

---

## The list

**Settings > Appearance > Announcements** lists every announcement that has not ended, with these columns:

| Column | Meaning |
|---|---|
| **Enabled** | Whether it shows under the header from its start until its end (from 7.3.0) |
| **Message** | The text under the header |
| **Type** | Info, Warning or Danger |
| **Start date** | When it starts to show; `–` when it shows at once |
| **End date** | When it ends; `–` when it shows until deleted |
| **Created by** | Who added it |

A click on a row, or **Edit** in its row menu, opens the announcement's page. The menu also has **Enable** or **Disable**, and **Delete**.

Once its end date passes, an announcement is deleted: the list only keeps the ones to come and the ones showing.

---

## An announcement's page

From 7.3.0 each announcement opens on its own page, at `/settings/announcements/<id>`, with one tab, **Details**.

It holds the message, the type, the start and end dates and the **Enabled** switch, all written by **Save**. **Delete** removes the announcement. The page's title names it by the first characters of its message.

---

## Turning an announcement on or off

From 7.3.0 each announcement is turned on or off on its own, with its **Enabled** switch.

A new announcement is enabled. **Disable** in its row menu hides it under the header at once and keeps it in the list, and **Enable** shows it again from its start date until its end date. The **Enabled** switch on its page does the same once saved with **Save**.

---

## Announcements as code

From 7.8.0 the [config seed](seed/) can declare announcements in its `announcements` section, and a repository can hold them for [Config as code](repositories/config-as-code.html).

There an announcement also has a name, which it is found by. See [Labels and announcements](repositories/config-types.html#labels-and-announcements) for the format. One declared in the seed stays editable in the app, and the next apply writes the seed's values again where they differ.

---

## The Show announcements switch of 7.2

Up to 7.2, a **General** tab had a **Show announcements** switch that turned all of them on or off at once.

From 7.3.0 that switch is gone. When it was off, the upgrade disables every announcement, so none starts to show: enable the ones you want again.
