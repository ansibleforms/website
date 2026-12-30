---
layout: default
title: Appearance
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
---

# Appearance
{: .no_toc }

The defaults, the name, the logo, the browser icon, the header links and the labels beside the logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: make the instance look like yours, under **Settings > Appearance**, with the `showSettings` role option. The `showAppearanceSettings` role option alone also opens these pages, announcements included, without the rest of the settings.

The pages of this group are **Defaults**, **Branding**, **Links**, **Labels** and **Announcements**; announcements have a page of their own, [Announcements](announcements.html). From 7.12.0 **Branding** holds the name, the logo and the icon in three tabs, **Name**, **Logo** and **Icon**; before, each was a page of its own. A saved default, name, link or label shows at once in every open browser.

These settings can also be kept in the [config seed](seed/) or in a repository, as [Config as code](repositories/config-as-code.html). A field the seed declares is read only on its page.

---

## Defaults

**Defaults** sets how the app looks for a user who has not made a choice of their own in their [preferences](profile/preferences.html); a user's own choice always wins:

| Field | Choices | Without a choice |
|---|---|---|
| **Default theme** | Follow the browser, Light, Dark or Color, with one of 12 colours for Color | Follow the browser (Light up to 7.2) |
| **Default language** | The languages of the app, kept in [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | English |
| **Default forms view** | Tiles or List, for the forms page | Tiles |
| **Default menu width** | 16 to 32 rem, for the left menus | 21 rem |
| **Default time zone** | UTC, each user's browser, or any zone by name | UTC |
| **Default date format** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` or `DD.MM.YYYY`, shown with today's date | `YYYY-MM-DD` |

The language is an environment variable and applies without a restart. With [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) set to `0` the page shows it read-only.

The menu width is for the left menus of users who set none of their own, by dragging an edge or in their [preferences](profile/preferences.html).

From 7.11.0 the page is in the tabs of the profile's preferences: **Theme** first, then the others in alphabetical order of their title in the user's language, in English **Date and time** (time zone and date format, with a preview of the time now), **Language** and **Layout** (forms view and menu width). Its search box lists the matches under each tab's name.

### Following the browser

From 7.3.0 **Follow the browser** shows each user the light or dark theme their browser asks for, and changes with it.

It is the default when no default theme is chosen, so a new installation follows the browser. Hovering one of the colours of **Color** previews the app in that colour; the theme you had comes back when the pointer leaves, and nothing is kept until **Save**.

---

## Name

**Branding > Name** holds the **Application name**, shown in the browser tab and on the sign-in page. Empty, the browser tab shows `AnsibleForms` and the sign-in page shows no name.

---

## Logo

**Branding > Logo** replaces the AnsibleForms logo in the header with your own image, shown in every theme:

| Rule | Value |
|---|---|
| Types | PNG, JPEG, WEBP, GIF and SVG |
| Largest file | 900 KB |
| Size in the header | At most 200 × 33 px, its proportions kept |

Pick a file, look at its preview under **New logo**, then click **Upload**. **Current logo** shows the logo in use and the size the header shows it at. **Remove custom logo** brings back the default logo, which follows the theme.

---

## Icon

**Branding > Icon** replaces the icon of AnsibleForms in the browser tab and in bookmarks:

| Rule | Value |
|---|---|
| Types | PNG, ICO, SVG, WEBP, GIF and JPEG |
| Largest file | 256 KB |
| Best result | A square image of at least 64 × 64 px, or an SVG |

Pick a file, look at its preview under **New icon**, then click **Upload**; **Remove custom icon** brings back the default icon.

---

## Links

**Links** sets the links of the header, for every signed-in user, in two tabs.

**Built-in** has the **Designer** switch, kept in [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) and applied without a restart. Switched off, the designer is gone for everyone: its link, its page and its API.

From 7.14.0 it also has the **Observability** switch, kept in [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), on by default and applied without a restart too. Switched off:

- The [Observability pages](observability/) are gone for everyone, admins too, and their addresses are not found.
- The [audit log](observability/audit-log.html) and the [server log](production/logs.html) stay for those who may read them, and the header's link is named **Logs**.
- Nothing is added to the history these pages keep. What was kept before is removed after 90 days.
- The API keeps answering those with the role option.

**Custom** holds your own links, such as a wiki, a runbook or a support portal. **Add link** adds a row with these fields:

| Field | Meaning |
|---|---|
| **Icon** | The icon before the label, picked from a list |
| **Label** | The text of the link, 30 characters at most |
| **Address** | A site (`https://…`) or a page of the app (`/forms/all`) |
| **New tab** | Opens the link in a new browser tab |

The buttons of a row move it: **→** puts the link inside the link above it, which then opens as a menu in the header, **←** takes it back out to the header, and the arrows up and down move it (a menu with the links inside it). A menu needs no address of its own.

The header holds at most 5 of your links after the built-in ones, and at most 10 inside each menu.

---

## Labels

Labels beside the logo say which instance this is, such as PRODUCTION or EU.

### The list of labels

From 7.3.0 **Settings > Appearance > Labels** holds several labels beside the header's logo, such as PRODUCTION and EU:

| Column | Meaning |
|---|---|
| **Enabled** | Whether the label shows beside the logo and on the sign-in page |
| **Label** | Its text, shown as the coloured pill the header shows |

The rows are in the header's order. A click on a row, or **Edit** in its row menu, opens the label's page; the row menu also has **Enable** or **Disable**, whichever applies, **Move up** and **Move down** to change the order, and **Delete**.

The header and the sign-in page show the enabled labels in their order. Past three, a grey **+N** holds the others in its tooltip, and a phone shows the first label and the **+N**. A saved label shows at once in every open browser.

### Adding a label

**Add label** opens a dialog with the label's two fields, both required:

| Field | Meaning |
|---|---|
| **Label** | The text of the label, such as PRODUCTION, 40 characters at most |
| **Colour** | Blue, green, amber, orange, red or grey, as round swatches; red at first |

A preview shows the header with every enabled label and the new one as it is typed. A new label is enabled and comes after the others. Its page has one tab, **Details**, with the same fields, its **Order** among the labels (lowest first), the **Enabled** switch and the preview, all written by **Save**.

### The environment label of 7.2

Up to 7.2, **Settings > Appearance > Environment** set a single label beside the logo.

With one label, PRODUCTION EU and PRODUCTION US both read PRODUCTION when several instances are open side by side. From 7.3.0 the upgrade makes that label the first of the list, with its text, its colour and whether it showed, and up to 7.13 the old **Environment** address opens the list.

### Labels in the config seed

From 7.3.0 the [config seed](seed/) declares labels in its `labels` section, each with its text and optionally its colour:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` is one of `blue`, `green`, `amber`, `orange`, `red` or `grey`, and `position` orders them, lowest first. A label declared in the seed is read only on its page, as every [managed object](seed/managed-objects.html).
