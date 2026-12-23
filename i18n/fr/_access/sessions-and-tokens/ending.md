---
layout: default
title: "Fin anticipée"
parent: "Sessions et jetons"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Fin anticipée
{: .no_toc }

Déconnecter un utilisateur, révoquer un jeton, ou mettre fin à toutes les sessions d'un coup
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : un jeton prend normalement fin à son expiration. Ces événements y mettent fin immédiatement, sur chaque nœud d'application.

---

## Ce qui y met fin plus tôt

Chaque événement met fin à une connexion, à un jeton d'API ou à tout ce qu'a l'utilisateur :

| Événement | Ce qui prend fin |
|-------|-----------|
| **Se déconnecter** | Cette connexion seulement : son jeton d'accès et son jeton de rafraîchissement. Les autres navigateurs et les jetons d'API de l'utilisateur continuent |
| Un changement de mot de passe, par l'utilisateur ou par un admin | Chaque session et chaque jeton d'API de l'utilisateur, sur tous les appareils |
| L'interrupteur **Autoriser la connexion** d'un utilisateur désactivé, ou un utilisateur local supprimé | Chaque session et chaque jeton d'API de l'utilisateur |
| **Terminer les sessions** sur la page d'un [utilisateur externe](../users-and-groups/external.html) (LDAP ou SSO) | Chaque session et chaque jeton d'API de l'utilisateur ; il peut se reconnecter sauf s'il est bloqué |
| **Révoquer** sur un jeton d'API | Ce seul jeton d'API |

Un jeton d'un fournisseur d'[authentification JWT](../authentication/jwt.html) n'est pas un jeton d'AnsibleForms : ni **Terminer les sessions** ni une révocation n'y met fin. Désactiver **Autoriser la connexion** pour l'utilisateur le fait refuser en moins de 30 secondes ; sinon, il dure jusqu'à l'expiration fixée par le fournisseur.

---

## Lequel utiliser

Choisissez le plus limité qui suffit :

| Situation | Que faire |
|---|---|
| Un utilisateur a laissé un navigateur ouvert quelque part | Un utilisateur LDAP ou SSO : **Terminer les sessions**. Un utilisateur local : définissez un nouveau mot de passe, sur sa page |
| Un utilisateur quitte l'entreprise | Désactivez **Autoriser la connexion** : voir [Bloquer une connexion](../users-and-groups/blocking-a-sign-in.html) |
| Un jeton d'API a fuité | **Révoquer** ce jeton, dans l'onglet **Jetons d'API** de l'utilisateur, et en créer un nouveau |
| Vous ne savez pas ce qui a fuité | [Mettre fin à toutes les sessions d'un coup](#ending-every-session-at-once) |

Seul un admin peut faire cela sur un compte que nomme le rôle admin : voir [Comptes qui donnent l'administration](../users-and-groups/admin-accounts.html).

---

## Depuis un script

Un script met fin à son propre jeton d'API en se déconnectant avec lui, par exemple à la fin d'un pipeline :

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

Le script d'un admin liste et révoque les jetons d'un utilisateur, ou met fin à ses sessions, avec ces appels :

| Appel | Ce qu'il fait |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Liste les jetons d'API d'un utilisateur local, chacun avec son `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Révoque l'un d'eux |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | La même liste pour un utilisateur externe, avec `ldap`, `azuread` ou `oidc` comme source |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Révoque l'un d'eux |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Met fin à toutes les sessions et à tous les jetons d'API d'un utilisateur externe |

---

## Mettre fin à toutes les sessions d'un coup

Modifier [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) met fin à toutes les sessions et à tous les jetons d'API de l'instance au démarrage suivant. Tout le monde se reconnecte, et chaque script a besoin d'un nouveau jeton d'API. Voir [La clé de signature](signing-key.html).
