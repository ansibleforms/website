---
layout: default
title: Switching it on
parent: Chat assistant
nav_order: 1
---

# Switching it on
{: .no_toc }

Enable the assistant and offer forms in it
{: .fs-6 .fw-300 }

---

The assistant requires all four of the following:

1. **`ENABLE_CHAT=1`** - the environment variable. Switched on or off on the settings page (the **General** tab), it applies at once, without a restart; while it is off, the chat endpoints answer `404`. See [`ENABLE_CHAT`](../customization/features.html#env_ENABLE_CHAT).
2. **A model provider** - Settings -> System -> **Chat assistant**, under Connections up to 7.13 (or the [config seed](../seed) on Kubernetes).
3. **Forms that take part** - `enableForChat: true` on each form; the assistant ignores all others.
4. **Users who may use it** - the role option `allowChat` (default: true). Set `allowChat: false` on a role to exclude its members.

The chat button appears for a user once the first two and the last are met; without a form that takes part, the assistant has nothing to offer.
