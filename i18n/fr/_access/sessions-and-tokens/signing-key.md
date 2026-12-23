---
layout: default
title: "La clé de signature"
parent: "Sessions et jetons"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# La clé de signature
{: .no_toc }

La clé derrière chaque jeton, sur un ou plusieurs nœuds
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : `ACCESS_TOKEN_SECRET` signe chaque session et chaque jeton d'API, si bien que quiconque le détient peut créer les siens.

---

## Définir la clé

Mettez [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) à un long texte aléatoire avant que l'instance ne soit utilisée :

```bash
openssl rand -hex 32
```

Il se définit uniquement dans l'environnement : les pages de paramètres ne l'affichent ni ne le modifient jamais, et les sauvegardes l'omettent. Gardez-en une copie dans votre gestionnaire de secrets, à côté du [secret de chiffrement](../security/secrets.html).

---

## Quand elle n'est pas définie

AnsibleForms génère alors une clé aléatoire à chaque démarrage, et journalise un avertissement `[SECURITY]` :

- Chaque redémarrage déconnecte tout le monde.
- Chaque jeton d'API cesse de fonctionner au redémarrage, y compris ceux qui n'expirent jamais.
- Un nœud avec `AF_ROLE=controller` refuse de démarrer.

---

## Plusieurs nœuds

Tous les nœuds du contrôleur ont besoin du même `ACCESS_TOKEN_SECRET`, pour qu'un jeton donné par l'un soit accepté par les autres. La liste des jetons auxquels il a été mis fin est dans la base de données : une déconnexion ou une révocation sur un nœud vaut pour tous. Voir [Mise à l'échelle](../production/scaling.html).

---

## Changer la clé

1. Définissez la nouvelle valeur sur chaque nœud d'application.
2. Redémarrez-les.
3. Les utilisateurs se reconnectent, et les propriétaires de jetons d'API en créent de nouveaux.

Cela ne touche pas aux mots de passe et identifiants stockés dans la base de données : c'est `ENCRYPTION_SECRET` qui les protège.
