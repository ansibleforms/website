---
layout: default
title: Managing delegations
parent: Approvals
nav_order: 3
---

# Managing delegations
{: .no_toc }

Who may delegate, and the delegations of every user
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the role option, the list in Settings, and delegations kept in files.

---

## Who may delegate

Every user may, unless one of their roles turns the `allowApprovalDelegation` role option off (see [Role options](../../repositories/role-options.html)). Then the view says so and offers no **New delegation**.

---

## Every delegation, in Settings

**Settings > Access > Delegations** lists the delegations of every user, for those with the `showSettings` or, from 7.13.0, the `showAccessSettings` role option, with the icon of a user, a group or a role before each delegate. **Add delegation** and **Edit** open the same dialog, with **User** as well. A delegation can also come from a repository with the **Delegations** usage type, in a `controller_approval_delegations:` list (see [Config as code](../../repositories/config-types.html#approval-delegations)), or from the config seed's `approval_delegations:` section:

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
