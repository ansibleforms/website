---
layout: default
title: Approvals
parent: Your profile
nav_order: 6
---

# Approvals
{: .no_toc }

Hand your approvals to a user, a group or a role while you are away
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What a delegation does

From 7.12.0 a delegation hands your approvals to someone else for a while, for a holiday for instance. It goes to one of three:

- **A user**: that user votes for you.
- **A group**: any member of the group votes for you.
- **A role**: anyone with the role votes for you.

From its first day to its last, both included, in the app's time zone (**Settings > Appearance > Defaults**), your delegate approves or rejects for you on every approval stage that names you: by one of your roles, one of your groups or your user. See [Delegation](../forms/approval.html#delegation) on the approval page.

- A group or a role is matched when the vote is cast: whoever is in it then may vote for you.
- You count once in the stage's quorum, whoever votes for you.
- The job's votes say who voted and for whom: `approved by john, for ldap/maria`.
- Through a group or a role they say which one too: `approved by john (ldap/DBAs), for ldap/maria`.
- Your delegate never votes for you on a job you launched yourself, unless the approval sets `allowSelf`.
- Your delegate cannot hand on what you delegated, and a delegation does nothing while either of you is blocked.
- Groups are those of the last sign-in: a directory user who never signed in has none yet.

---

## The view

From 7.12.0 **Profile > Approvals** is in two tabs, each a table with its count beside its name:

- **My delegations** (`/profile/approvals`): the delegations you gave, with **Delegated to**, the first and last day and a comment.
- **Delegated to me** (`/profile/approvals/to-me`): the delegations that reach you, with **Delegated by**, read only.

**Delegated to me** lists those given to you by name, and those that reach you through one of your groups or roles. Its **Delegated to** column shows which. Each tab has the usual search, **Columns** and **Export CSV** on the title line.

---

## A new delegation

**New delegation**, on the title line of **My delegations**, opens a dialog. Its first field, **Delegate to**, picks the kind: **User**, **Group** or **Role**. The field under it follows the choice:

- **User**: `ldap/maria`. Who approves for you, as type/username; a bare name is a local user.
- **Group**: `ldap/DBAs`. Any member of the group may approve for you.
- **Role**: `dba`. Anyone with the role may approve for you.

While you type, it suggests your own groups and roles, and every user, group and role when you may see them in Settings. A name it does not know is still accepted, such as a directory user who has not signed in yet.

Then **Start** and **End**, the first and the last day, and an optional **Comment**, for instance why.

- A delegation to yourself, one that ends before it starts, or one that overlaps another of yours is refused.
- **Remove delegation**, in a row's menu, ends one.
- A delegation kept in a repository shows a lock instead, and is changed in its files.

---

## Who may delegate

Every user may, unless one of their roles turns the `allowApprovalDelegation` role option off (see [Role options](../repositories/roles.html#role-options)). Then the view says so and offers no **New delegation**.

---

## Every delegation, in Settings

**Settings > Access > Delegations** lists the delegations of every user, for an admin, with the icon of a user, a group or a role before each delegate. **New** and **Edit** open the same dialog, with **User** as well. A delegation can also come from a repository with the **Delegations** usage type, in a `controller_approval_delegations:` list (see [Config as code](../repositories/config-as-code.html#approval-delegations)), or from the config seed's `approval_delegations:` section:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` is `user`, `group` or `role`, `user` when left out, and says what `delegate_to` names. Each entry is found by its user and first day.
