---
layout: default
title: "Sauvegardes et clé perdue"
parent: "Clés de chiffrement"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Sauvegardes et clé perdue
{: .no_toc }

Restaurer sur un autre hôte, ou repartir sans l'ancienne clé
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : une sauvegarde contient les secrets stockés sous forme chiffrée, et jamais la clé dont ils ont besoin.

---

## Ce dont une sauvegarde a besoin

Une sauvegarde omet volontairement `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` et `ACCESS_TOKEN_SECRET` : celui qui trouve la sauvegarde ne peut pas lire les secrets qu'elle contient. Gardez avec chaque sauvegarde, à un autre endroit, la clé utilisée au moment où elle a été faite. Voir [Sauvegardes](../../production/backups.html).

---

## Restaurer la sauvegarde

Ce qu'il faut définir dépend de la clé du serveur sur lequel vous restaurez :

| Le serveur a | Que faire |
|---|---|
| La clé avec laquelle la sauvegarde a été faite | Rien de plus : restaurez-la |
| Une autre clé, par exemple sur un nouvel hôte ou parce que la clé a changé depuis | Restaurez-la, donnez à `ENCRYPTION_SECRET_PREVIOUS` la clé de la sauvegarde et redémarrez : les secrets restaurés sont [rechiffrés](changing.html) avec la clé du serveur |

Jusqu'à ce redémarrage, tout ce qui utilise un secret stocké ne parvient pas à se connecter.

---

## Quand la clé est perdue

Rien ne peut faire revenir les secrets stockés : ni AnsibleForms, ni une sauvegarde. Cherchez d'abord aux endroits où une copie peut se trouver :

- Le `Secret` dans le cluster. Celui que le chart Helm a généré survit à `helm uninstall`.
- Le fichier d'environnement de l'application, et les sauvegardes de cet hôte.
- Un conteneur qui tourne encore, ou un conteneur arrêté : `docker inspect <container>` montre ses variables.

Sans la clé, le serveur refuse de démarrer, puisqu'il ne peut pas lire ce qui est stocké. Pour continuer sans les anciens secrets :

1. Arrêtez le serveur, et faites une copie de la base de données.
2. Définissez un nouvel `ENCRYPTION_SECRET`, et gardez-en cette fois une copie.
3. Supprimez la marque de l'ancienne clé dans la base de données :

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Démarrez le serveur. Les secrets stockés sont toujours là, mais illisibles.
5. Saisissez à nouveau chaque secret : les identifiants, les adresses de webhook, et la clé d'API de l'assistant de chat quand elle n'est pas un identifiant.

{: .warning }
> Ne le faites que si la clé est vraiment perdue. Si vous la retrouvez plus tard, seule la copie de la base de données de l'étape 1 peut encore être lue avec elle.

Les utilisateurs locaux se connectent comme avant. Les secrets conservés dans le [seed de configuration](../../seed/) reviennent au démarrage, et ceux d'un [dépôt](../../repositories/config-as-code.html) à son prochain pull.
