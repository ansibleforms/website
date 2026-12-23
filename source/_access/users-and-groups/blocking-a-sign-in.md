---
layout: default
title: Blocking a sign-in
parent: Users and groups
nav_order: 4
---

# Blocking a sign-in
{: .no_toc }

Keep a user out without deleting anything
{: .fs-6 .fw-300 }

---

For administrators: end a user's sessions and refuse their next sign-in.

The **Allow sign-in** switch on a user's page blocks the user, local or from a directory, without deleting anything.

Switched off and saved with **Save**, after a confirmation, the user's sessions and API tokens end at once and every sign-in is refused until you switch it on again. The users list has **Block sign-in** and **Allow sign-in** in each row's menu for the same, without a save. A token of a [JWT Authentication](../authentication/jwt.html) provider is refused within 30 seconds.

You cannot block the user `admin`, nor your own sign-in.
