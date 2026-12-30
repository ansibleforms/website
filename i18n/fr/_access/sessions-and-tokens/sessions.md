---
layout: default
title: "Sessions du navigateur"
parent: "Sessions et jetons"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sessions du navigateur
{: .no_toc }

Comment une session reste active, combien de temps elle dure, et quand un nouveau rôle lui parvient
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce qui se passe entre une connexion et une déconnexion.

---

## Comment fonctionne une session

Une connexion, par mot de passe ou par authentification unique, donne deux jetons au navigateur :

| Jeton | À quoi elle sert | Dure |
|---|---|---|
| Jeton d'accès | Envoyé avec chaque requête | `30m` par défaut |
| Jeton de rafraîchissement | Obtient une nouvelle paire de jetons une fois le jeton d'accès expiré | `24h` par défaut, et il ne sert qu'une fois |

1. Le navigateur envoie son jeton d'accès avec chaque requête.
2. Une fois ce jeton expiré, le navigateur demande une nouvelle paire avec son jeton de rafraîchissement, et renvoie la requête. L'utilisateur ne remarque rien.
3. Le nouveau jeton de rafraîchissement dure de nouveau toute sa durée, si bien qu'une session utilisée ne prend pas fin.
4. Un navigateur absent plus longtemps que ne dure le jeton de rafraîchissement revient à la page de connexion.

Les jetons sont conservés dans le stockage local du navigateur : tous les onglets partagent la session, et fermer le navigateur n'y met pas fin. **Se déconnecter** le fait.

---

## Combien de temps elle dure

Deux paramètres en décident. Une modification enregistrée dans **Paramètres > Système > Sécurité** dans l'onglet **Jetons** (**Général**, dans l'onglet **Authentification**, jusqu'à la 7.13), s'applique sans redémarrage, aux jetons donnés à partir de ce moment :

| Paramètre | Défaut | Ce qu'il décide |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Combien de temps un jeton d'accès intercepté pourrait servir, et au bout de combien de temps un nouveau rôle parvient à l'utilisateur |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Combien de temps un navigateur inactif reste connecté |

Écrivez l'unité avec le nombre : `15m`, `8h` ou `7d`. Un nombre seul est lu en millisecondes.

Par exemple, ceci déconnecte un navigateur après huit heures sans utilisation, si bien que les utilisateurs se connectent une fois par jour de travail :

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Un jeton de rafraîchissement est de toute façon oublié après 30 jours, par la [tâche système](../jobs/system-tasks.html) **Supprimer les jetons expirés**. Un `ACCESS_TOKEN_REFRESH_EXPIRATION` plus long garde donc un navigateur inactif connecté 30 jours au plus.

---

## Quand un changement de rôles lui parvient

Les rôles et les options de rôle d'une session sont recalculés chaque fois que le navigateur obtient une nouvelle paire de jetons :

| Ce qui a changé | Quand un utilisateur connecté le reçoit |
|---|---|
| Un rôle, dans l'application ou dans git | À la nouvelle paire suivante, donc dans le délai d'`ACCESS_TOKEN_EXPIRATION` |
| Les groupes d'un utilisateur local | De même |
| Les groupes d'un utilisateur LDAP ou SSO, dans son annuaire ou chez son fournisseur | À sa prochaine connexion, puisque c'est alors que les groupes sont lus |

Un utilisateur qui ne peut pas attendre se déconnecte et se reconnecte. Pour retirer un accès immédiatement, [mettez fin à ses sessions](ending.html).
