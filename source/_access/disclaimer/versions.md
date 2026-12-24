---
layout: default
title: Versions
parent: Disclaimer
nav_order: 2
---

# Versions
{: .no_toc }

Add, enable, change and delete a version of the disclaimer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: each version keeps one text as it was agreed to, so you can always tell what a user accepted.

---

## The list of versions

From 7.3.0 **Settings > Access > Disclaimer** lists the versions, the latest first:

| Column | Meaning |
|---|---|
| **Enabled** | Whether this is the version users accept; at most one is enabled |
| **Version** | Its number, counted up from 1 |
| **Title** | The title of its dialog |
| **Published by** | Who added it |
| **Published** | When |
| **Acceptances** | How many users accepted it |

A click on a row, or **Edit** in its row menu, opens the [version's page](#a-versions-page). The menu also has **Enable** or **Disable**, and **Delete**.

---

## Adding a version

**Add disclaimer** opens a dialog for a new version, with the next number, which is not enabled until you enable it:

| Field | Meaning |
|---|---|
| **Title** | The title of the dialog, such as Terms of use, at most 200 characters |
| **Text** | What users agree to, at most 20000 characters. Plain text: line breaks are kept |
| **Checkbox** | What users tick before they can accept, at first "I have read and agree to these terms.", at most 200 characters |

All three are required. The version enabled until then stays the one users accept, so a new text can be prepared ahead of time.

---

## A version's page

From 7.3.0 each version has a page of its own, with two tabs:

| Tab | What it holds |
|---|---|
| **Details** | The title, the text, the checkbox label and the **Enabled** switch, all written by **Save** |
| **Acceptances** | Who accepted this version, see [Acceptances](acceptances.html) |

**Preview** shows the dialog as users will see it, with your changes before they are saved. The search box above the tabs searches both at once: the fields under **Details** and the rows under **Acceptances**.

---

## Enabling a version

**Enable** in a row menu, or the **Enabled** switch on the version's page, makes that version the one users accept and turns the others off.

Users who already accepted that version are not asked again, so an earlier version can be enabled again without asking everyone.

**Disable** on the enabled version turns the disclaimer off until a version is enabled again; the versions and acceptances stay.

---

## Changing the text

**Save** on a changed title, text or checkbox label that users already accepted asks **Ask everyone again?**:

| Answer | What happens |
|---|---|
| **Ask everyone again** | The acceptances of this version are cleared, and every user accepts it again |
| **Keep as a correction** | The text is rewritten, such as for a typo, and the acceptances still count: no one is asked again |

A version nobody accepted yet is saved without asking.

Both answers replace the text users agreed to. When you need to keep it, and who accepted it, [add a new version](#adding-a-version) and enable that one.

---

## Deleting a version

**Delete**, in the row menu or on the version's page, removes the version **and the record of who accepted it**. Deleting the enabled version turns the disclaimer off.

To stop asking users but keep the record, disable the version instead.
