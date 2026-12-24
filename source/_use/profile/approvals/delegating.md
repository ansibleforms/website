---
layout: default
title: Delegating your approvals
parent: Approvals
nav_order: 2
---

# Delegating your approvals
{: .no_toc }

Let someone else approve for you while you are away
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For everyone who approves jobs: what a delegate may do, and how to name one.

---

## What a delegation does

From 7.12.0 a delegation hands your approvals to someone else for a while, for a holiday for instance. It goes to one of three:

- **A user**: that user votes for you.
- **A group**: any member of the group votes for you.
- **A role**: anyone with the role votes for you.

From its first day to its last, both included, in the app's time zone (**Settings > Appearance > Defaults**), your delegate approves or rejects for you on every approval stage that names you: by one of your roles, one of your groups or your user. See [Delegation](../../forms/approval.html#delegation) on the approval page.

- A group or a role is matched when the vote is cast: whoever is in it then may vote for you.
- You count once in the stage's quorum, whoever votes for you.
- The job's votes say who voted and for whom: `approved by john, for ldap/maria`.
- Through a group or a role they say which one too: `approved by john (ldap/DBAs), for ldap/maria`.
- Your delegate never approves for you a job you launched yourself, unless the approval sets `allowSelf`, but may reject it.
- Your delegate cannot hand on what you delegated, and a delegation does nothing while either of you is blocked.
- The bell and **Jobs > Waiting for approval** show your delegate the jobs that wait for you. A message still goes only to the addresses and channels the form names, so tell your delegate, or use a shared channel.
- Your delegate can vote from Slack too: the vote counts for you there as in the app.
- Groups are those of the last sign-in: an external user (LDAP or SSO) who never signed in has none yet.

---

## The Approvals view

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

A role is picked from a list of every role of the app. A user or a group is typed: it suggests your own groups, and every user and group when you may see them in Settings. A name it does not know is still accepted, such as an external user (LDAP or SSO) who has not signed in yet.

Then **Start** and **End**, the first and the last day, and an optional **Comment**, for instance why.

- A delegation to yourself, one that ends before it starts, or one that overlaps another of yours is refused.
- **Remove delegation**, in a row's menu, ends one.
- A delegation kept in a repository or in the config seed shows a lock instead, and is changed there.
- A delegation that has ended is no longer listed.
- With the [role option](../../repositories/role-options.html) `allowApprovalDelegation` turned off you cannot delegate, and the delegations you already made no longer count.
