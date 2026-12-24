---
layout: default
title: Disclaimer
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
---

# Disclaimer
{: .no_toc }

Terms every user accepts once before using the app, recorded with who accepted which version and when
{: .fs-6 .fw-300 }

---

For administrators: ask every user to accept terms of use, under **Settings > Access > Disclaimer**, with the `showSettings` or, from 7.13.0, the `showAccessSettings` role option.

---

## How it works

A disclaimer is a title, a text and a checkbox, kept in numbered versions:

1. You [add a version](disclaimer/versions.html#adding-a-version) with your text. Nobody sees it yet.
2. You [enable it](disclaimer/versions.html#enabling-a-version). One version at most is enabled: the one users accept.
3. Every user [accepts it once](disclaimer/what-users-see.html), after signing in, and the app does nothing else for them until then.
4. Each [acceptance](disclaimer/acceptances.html) is recorded: who, which version, when and from where.

With no version enabled, nobody is asked anything.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [What users see](disclaimer/what-users-see.html) | The dialog, when it comes back, and what the API answers until then |
| [Versions](disclaimer/versions.html) | Add, enable, change and delete a version |
| [Acceptances](disclaimer/acceptances.html) | Who accepted, and asking some users again |
| [In git](disclaimer/in-git.html) | Keep the versions in a repository or in the seed |

From 7.3.0 the page lists every version, and each version has a page of its own. Up to 7.2 it had three tabs instead (**General**, **Versions** and **Acceptances**); the upgrade keeps every version.
