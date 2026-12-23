---
layout: default
title: Preferences
parent: Your profile
nav_order: 2
---

# Preferences
{: .no_toc }

Language, theme, dates and menu width
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The preferences

The Preferences view changes how AnsibleForms looks for you. Each choice is stored in the browser where you make it, so another browser or computer starts from the defaults.

| Setting | Choices | Also set from |
|---|---|---|
| Language | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (Japanese), 简体中文 (Simplified Chinese) | the flag in the header |
| Theme | Follow the browser, Light, Dark, or Color (a header in a color you pick) | the sun icon in the header |
| Forms view | Tiles or List | the button on the Forms page |
| Menu width | 16 to 32 rem | dragging a menu's edge |
| Time zone | UTC, this browser's zone, or any zone by name | only here |
| Date format | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` or `DD.MM.YYYY` | only here |

From 7.11.0 the view is in tabs, each at its own address (`/profile/preferences/<tab>`): **Theme** first, then the others in alphabetical order of their title in your language, in English **Date and time** (time zone and date format), **Language** and **Layout** (forms view and menu width, at `/profile/preferences/appearance`). The search box above them lists the settings that match under their tab's name. A choice is a draft until **Save**, and leaving the view with a change unsaved asks first.

**Follow the browser** turns light or dark as the browser does, and changes with it. It is the default theme from 7.3.0, unless your administrator picks another one. Hovering a color of the **Color** theme, here or in the header's theme menu, previews the app in that color, and the previous theme comes back when the pointer leaves the palette; nothing changes until a click.

---

## The left menus

From 7.11.0 the left menus of the Designer, Settings, Jobs and your profile, and the forms page's category list, can be resized and hidden.

Drag a left menu's right edge to make it between 16 and 32 rem wide, 21 rem unless your administrator set another default: every left menu takes the new width. A double-click on the edge brings back the default width.

The menu button, three lines before the logo in the header, hides the left menu and shows it again. Hovered, its lines turn into an arrow pointing where a click takes the menu: left while it shows, right while it is hidden. The button shows only on a page with a left menu, and from tablet width up, as on a phone the menu sits above the page.

The width, and whether the menu is hidden, are kept in this browser like the other preferences.

---

## Desktop notifications

From 7.12.0 desktop notifications have their own view, **Profile > Notifications**, described on [Notifications](notifications.html); before, they were a tab here.

---

## Time zone

Dates and times across AnsibleForms are shown in the time zone you select. This includes job start and end times, the audit log, the status page, backups, stored jobs, and the expiry of an API token. Once saved, the new time zone applies on every page at once, without a reload. A time shows its zone's short name after it, such as `2026-10-12 09:00:00 CEST`.

Until you pick one, the time zone your administrator set for everyone applies (**Settings > Appearance > Defaults**, see [Appearance](../appearance.html)), **UTC** unless changed. **This browser** follows the time zone of your computer, and the list contains every zone by name, such as `Europe/Madrid`. The card shows the current time in the selected zone and format.

---

## Date format

The date format sets how the date part of every date reads, each choice shown with today's date: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` or `DD.MM.YYYY`. Until you pick one, your administrator's default date format applies, `YYYY-MM-DD` unless changed. Like the other choices, it is kept in this browser.

---

## What keeps the server's times

Two exceptions keep the server's own times:

- **The server log and job output** are text containing the times the server wrote into them.
- **Times you enter**, such as when a planned job should run, and cron schedules, work as before.
