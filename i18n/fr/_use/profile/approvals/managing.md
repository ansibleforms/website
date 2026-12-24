---
layout: default
title: "Gérer les délégations"
parent: "Approbations"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Gérer les délégations
{: .no_toc }

Qui peut déléguer, et les délégations de tous les utilisateurs
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : l'option de rôle, la liste dans les paramètres, et les délégations conservées dans des fichiers.

---

## Qui peut déléguer

Tout utilisateur le peut, sauf si l'un de ses rôles désactive l'option de rôle `allowApprovalDelegation` (voir [Options de rôle](../../repositories/role-options.html)). La vue l'indique alors et ne propose pas **Nouvelle délégation**.

---

## Toutes les délégations, dans les paramètres

**Paramètres > Accès > Délégations** liste les délégations de tous les utilisateurs, pour ceux qui ont l'option de rôle `showSettings` ou, depuis la 7.13.0, `showAccessSettings`, avec l'icône d'un utilisateur, d'un groupe ou d'un rôle devant chaque délégué. **Ajouter une délégation** et **Modifier** ouvrent la même boîte de dialogue, avec aussi **Utilisateur**. Une délégation peut aussi venir d'un dépôt avec le type d'usage **Délégations**, dans une liste `controller_approval_delegations:` (voir [Configuration en tant que code](../../repositories/config-types.html#approval-delegations)), ou de la section `approval_delegations:` du seed de configuration :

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

`delegate_type` vaut `user`, `group` ou `role`, `user` s'il est omis, et dit ce que `delegate_to` désigne. Chaque entrée est retrouvée par son utilisateur et son premier jour.
