---
layout: default
title: "Ce que voient les utilisateurs"
parent: "Avertissement"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Ce que voient les utilisateurs
{: .no_toc }

La boîte de dialogue, quand elle revient, et ce que l'API répond d'ici là
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce qu'un avertissement activé change pour les utilisateurs et pour les scripts.

---

## La boîte de dialogue

Avec une version activée, chaque utilisateur qui se connecte la reçoit dans une boîte de dialogue avant toute chose, admins compris :

1. Il lit son titre et son texte.
2. Il coche la case, puis clique sur **Accepter**. **Refuser**, en rouge, le déconnecte à la place.

Depuis la 7.3.0, la page derrière la boîte de dialogue est floutée jusqu'à sa réponse.

---

## Quand on redemande aux utilisateurs

Un utilisateur accepte chaque version une seule fois, si bien que la connexion suivante ne redemande rien. Ces actions, elles, le font :

| Ce que fait un admin | À qui on redemande |
|---|---|
| Active [une autre version](versions.html#enabling-a-version) | Chaque utilisateur qui n'a pas accepté celle-là |
| Enregistre un [texte modifié](versions.html#changing-the-text) avec **Redemander à tout le monde** | Chaque utilisateur |
| Utilise [**Redemander**](acceptances.html#asking-users-again) sur des acceptations | Ces utilisateurs |

La boîte de dialogue leur est présentée à leur prochaine page ou action, sans nouvelle connexion.

---

## Ce que répond l'API

Tant que l'utilisateur n'a pas accepté, l'API répond aux appels de sa session par le statut `403` et le code `disclaimer_required`. Trois choses continuent de fonctionner :

- `/api/v2/disclaimer`, pour le lire, l'accepter ou le refuser.
- `/api/v2/profile`, le profil de l'utilisateur lui-même.
- Les événements en direct que suit le navigateur.

Rien n'est jamais demandé à un [jeton d'API](../profile/api-token.html), puisqu'un script n'a personne pour cliquer.
