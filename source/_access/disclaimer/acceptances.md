---
layout: default
title: Acceptances
parent: Disclaimer
nav_order: 3
---

# Acceptances
{: .no_toc }

Who accepted which version, and asking some users again
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the record of each user's answer, for an audit or to ask again.

---

## Who accepted

The **Acceptances** tab of a [version's page](versions.html#a-versions-page) lists them, latest first:

| Column | Meaning |
|---|---|
| **User** | The username |
| **Sign-in** | How they signed in: Local, LDAP, Microsoft Entra ID or OpenID Connect |
| **Accepted** | When |
| **IP address** | Where from |
| **Browser** | Their browser |

The list can be exported, as every table. Behind a reverse proxy, set `TRUST_PROXY` so that the address is the user's and not the proxy's: see [Client addresses](../production/reverse-proxy.html#client-addresses).

---

## Asking users again

From 7.3.0 chosen users can be asked to accept a version again, without asking everyone:

1. Open the version, and its **Acceptances** tab.
2. Use **Ask again** in a user's row menu, or tick several rows and use **Ask again** above the list.
3. Confirm.

Their acceptances are cleared, and they get the disclaimer at their next page or action, without signing in again.

---

## In the audit log

The [audit log](../production/logs.html#audit-trail) also records each acceptance, each decline and each change of the disclaimer. A decline shows there, not on the **Acceptances** tab.
