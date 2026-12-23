---
layout: default
title: "Acceptations"
parent: "Avertissement"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Acceptations
{: .no_toc }

Qui a accepté quelle version, et redemander à certains utilisateurs
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : la trace de la réponse de chaque utilisateur, pour un audit ou pour redemander.

---

## Qui a accepté

L'onglet **Acceptations** de la [page d'une version](versions.html#a-versions-page) les liste, les plus récentes en premier :

| Colonne | Signification |
|---|---|
| **Utilisateur** | Le nom d'utilisateur |
| **Connexion** | Comment il s'est connecté : Local, LDAP, Microsoft Entra ID ou OpenID Connect |
| **Accepté** | Quand |
| **Adresse IP** | D'où |
| **Navigateur** | Son navigateur |

La liste peut être exportée, comme tous les tableaux. Derrière un reverse proxy, définissez `TRUST_PROXY` pour que l'adresse soit celle de l'utilisateur et non celle du proxy : voir [Adresses des clients](../production/reverse-proxy.html#client-addresses).

---

## Redemander aux utilisateurs

Depuis la 7.3.0, on peut demander à des utilisateurs choisis d'accepter à nouveau une version, sans le redemander à tout le monde :

1. Ouvrez la version, puis son onglet **Acceptations**.
2. Utilisez **Redemander** dans le menu de la ligne d'un utilisateur, ou cochez plusieurs lignes et utilisez **Redemander** au-dessus de la liste.
3. Confirmez.

Leurs acceptations sont effacées, et l'avertissement leur est présenté à leur prochaine page ou action, sans nouvelle connexion.

---

## Dans le journal d'audit

Le [journal d'audit](../production/logs.html#audit-trail) enregistre aussi chaque acceptation, chaque refus et chaque modification de l'avertissement. Un refus se voit là, pas dans l'onglet **Acceptations**.
