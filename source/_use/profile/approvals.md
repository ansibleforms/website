---
layout: default
title: Approvals
parent: Your profile
nav_order: 6
---

# Approvals
{: .no_toc }

Hand your approvals to another user while you are away
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What a delegation does

From 7.12.0 a delegation hands your approvals to another user for a while, for a holiday for instance.

From its first day to its last, both included, in the app's time zone (**Settings > Appearance > Defaults**), your delegate approves or rejects for you on every approval stage that names you: by one of your roles, one of your groups or your user. The job's votes say who voted and for whom, `approved by john, for ldap/maria`, and you count once in the stage's quorum, whoever votes. See [Delegation](../forms/approval.html#delegation) on the approval page.

- Your delegate never votes for you on a job you launched yourself, unless the approval sets `allowSelf`.
- Your delegate cannot hand on what you delegated, and a delegation does nothing while either of you is blocked.
- Your groups are those of your last sign-in: a directory user who never signed in has none yet.

---

## Your delegations

**Profile > Approvals** lists your delegations, with the user, the first and last day and a comment. **New delegation**, on the title line, opens a dialog:

| Field | What it takes |
|---|---|
| **Delegate to** | The user, as `<type>/<username>`: `ldap/john`, `entraid/anna`, or a bare name for a local user |
| **Start**, **End** | The first and the last day |
| **Comment** | Optional, for instance why |

A delegation to yourself, one that ends before it starts, or one that overlaps another of yours is refused. **Remove delegation**, in a row's menu, ends one. A delegation kept in a repository shows a lock instead, and is changed in its files.

Below, **Delegated to me** lists the delegations others gave you, read only.

---

## Who may delegate

Every user may, unless one of their roles turns the `allowApprovalDelegation` role option off (see [Role options](../repositories/roles.html#role-options)). Then the view says so and offers no **New delegation**.

---

## Every delegation, in Settings

**Settings > Access > Delegations** lists the delegations of every user, for an admin. **New** and **Edit** open the same dialog, with **User** as well. A delegation can also come from a repository with the **Delegations** usage type, in a `controller_approval_delegations:` list (see [Config as code](../repositories/config-as-code.html#approval-delegations)), or from the config seed's `approval_delegations:` section:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Each entry is found by its user and first day.
