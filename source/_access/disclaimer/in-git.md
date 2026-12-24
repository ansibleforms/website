---
layout: default
title: In git
parent: Disclaimer
nav_order: 4
---

# In git
{: .no_toc }

Keep the versions of the disclaimer in a repository or in the seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the texts can live in git, reviewed like any other file, from 7.8.0. Who accepted them stays in the app only.

---

## Where to write them

Both places take the same items:

| Place | Key | More on it |
|---|---|---|
| A repository with `use_for_disclaimer` | `controller_disclaimer:` | [Config as code](../repositories/config-as-code.html) and its [Disclaimer](../repositories/config-types.html#disclaimer) type |
| The config seed | `disclaimer:`, its versions under `items:` | [Example](../seed/example.html) |

For example, in a repository:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## The fields

A version is found by its number, so never change the number of one already in use:

| Field | Meaning |
|---|---|
| `version` | Its number, from 1. Required |
| `title`, `text`, `checkbox_label` | What the dialog shows: a title and a label of at most 200 characters, a text of at most 20000 |
| `enabled` | Whether users accept this one; one version at most |
| `ask_again` | With a changed title, text or label, `true` asks everyone who accepted it again |

---

## Changing a text in git

What to write depends on who should be asked again:

| What you want | What to change |
|---|---|
| Fix a typo, and ask no one again | The text of the version |
| Change the text, and ask everyone again | The text, with `ask_again: true` |
| New terms, and keep the record of the old ones | Add an entry with the next `version` and `enabled: true`, and set the old one to `enabled: false` |
