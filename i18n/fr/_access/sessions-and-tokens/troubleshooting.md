---
layout: default
title: "Dépannage"
parent: "Sessions et jetons"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Dépannage
{: .no_toc }

Des utilisateurs déconnectés trop tôt, et des scripts qui reçoivent un 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : partez de ce que voit l'utilisateur ou le script.

---

## Les utilisateurs sont déconnectés trop tôt

| Quand cela arrive | Pourquoi | Que faire |
|---|---|---|
| Après chaque redémarrage | `ACCESS_TOKEN_SECRET` n'est pas défini, donc chaque démarrage génère une nouvelle clé | [Le définir](signing-key.html#setting-it) |
| Après une nuit ou un week-end | Le navigateur est resté inactif plus longtemps que ne dure le jeton de rafraîchissement | Augmenter [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| De temps en temps, avec plusieurs nœuds du contrôleur | Les nœuds n'ont pas le même `ACCESS_TOKEN_SECRET` | Leur donner à tous le même |
| Juste après un changement de mot de passe | Un nouveau mot de passe met fin à toutes les sessions, celle-ci comprise | Rien : se connecter avec le nouveau |
| Quelques secondes ou minutes après chaque connexion | Une expiration sans unité, lue en millisecondes | Écrire `30m` ou `24h`, pas un nombre seul |

---

## Un script reçoit un 401

Le jeton n'est pas accepté. Vérifiez dans l'ordre :

1. **Il a expiré, ou il y a été mis fin.** Il n'est alors plus dans l'onglet **Jetons d'API** de l'utilisateur : créez-en un nouveau.
2. **L'utilisateur a changé son mot de passe, ou a été bloqué.** L'un comme l'autre met fin à tous ses jetons d'API.
3. **`ACCESS_TOKEN_SECRET` a changé**, ou n'est pas défini et l'application a été redémarrée. L'onglet peut encore lister le jeton.
4. **L'en-tête est incorrect.** C'est `Authorization: Bearer <token>`, sur une seule ligne.

---

## La création d'un jeton est refusée

| Message | Pourquoi |
|---|---|
| `Your role does not allow API tokens` | Aucun des rôles de l'utilisateur ne donne `allowApiTokens`, ou l'un d'eux la met à `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Un utilisateur SSO n'a pas confirmé chez le fournisseur dans les 10 dernières minutes. Se déconnecter puis se reconnecter ne suffit pas : utilisez **Nouveau jeton** dans le profil, qui redemande la connexion au fournisseur |
| `An API token cannot make another API token` | La requête a été envoyée avec un jeton d'API, ou avec le jeton d'un [fournisseur JWT](../authentication/jwt.html), au lieu d'une session |

---

## La réponse est 429

Trop de connexions ont échoué, ou trop de demandes de connexion sont venues d'une même adresse : le compte ou l'adresse est bloqué pendant un moment. Les limites sont décrites dans [Renforcement](../security/hardening.html).
