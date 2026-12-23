---
layout: default
title: Roles
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
---

# Roles
{: .no_toc }

Which forms users see, and what they may do in the app
{: .fs-6 .fw-300 }

---

For admins: the roles say who may sign in, which forms each user sees and runs, and what else they may do in the app.

---

## How roles work

A role names users and groups, and everyone it names gets what it gives. A form lists the roles that may run it in its `roles`.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # who gets the role
    options:
      allowJobRelaunch: true     # what it lets them do
```

| Question | Where the answer is |
|---|---|
| Which forms does a user see? | The ones that list one of their roles, see [Forms](../forms/) |
| What else may they do in the app? | The role's `options`: [Role options](role-options.html) |
| What if a user has several roles? | They see the forms of all of them; an option one of them turns off stays off: [How several roles combine](role-options.html#how-several-roles-combine) |
| What if no role names a user? | They still have the [`default` role](roles/admin-and-default.html#the-default-role), as every signed-in user |

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Who gets a role](roles/members.html) | Name users and groups, local or external, in a role |
| [The admin and default roles](roles/admin-and-default.html) | The two roles that are always there |
| [Role fields](roles/fields.html) | Everything a role can hold |
| [Role options](role-options.html) | What a role lets its members do, and how several roles combine |
| [Editing roles in the app](roles/editing.html) | The Roles page, its wizard, and who may change them |
| [Where roles are kept](roles/files.html) | In a git repository, or in a local folder |
