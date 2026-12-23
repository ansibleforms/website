---
layout: default
title: "Changer la clé"
parent: "Clés de chiffrement"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Changer la clé
{: .no_toc }

La définir pour la première fois, ou la remplacer, sans perdre un secret stocké
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : depuis la 7.3.0, un nouvel `ENCRYPTION_SECRET` rechiffre tous les secrets stockés au démarrage suivant. Dans les versions antérieures, chaque secret doit être saisi à nouveau.

---

## Fonctionnement

Le worker s'en charge à son démarrage, avant que quoi que ce soit d'autre écrive un secret :

1. Il détermine avec quelle clé les secrets stockés ont été chiffrés : la nouvelle, la précédente ou la clé publique par défaut.
2. Il déchiffre chaque secret avec cette clé, et le chiffre avec la nouvelle.
3. Il les enregistre tous en une fois : si quoi que ce soit échoue, rien n'est modifié et le serveur ne démarre pas.

Une instance sans `AF_ROLE` est son propre worker : la redémarrer suffit donc.

---

## Ce qu'il faut définir

Cela dépend de la clé utilisée jusqu'ici :

| Jusqu'ici | Que définir |
|---|---|
| Pas d'`ENCRYPTION_SECRET`, donc la clé publique par défaut | Seulement `ENCRYPTION_SECRET`, avec la nouvelle clé |
| Une clé à vous | `ENCRYPTION_SECRET` avec la nouvelle clé, et [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) avec l'ancienne, pour un seul démarrage |

---

## Étape par étape

Pour un seul serveur, avec l'ancienne clé sous la main :

1. Faites une [sauvegarde](../../production/backups.html), et gardez l'ancienne clé dans votre gestionnaire de secrets : la sauvegarde ne peut être lue qu'avec celle-là.
2. Laissez se terminer les playbooks en pause. Ce qu'ils ont enregistré n'est pas rechiffré, ils ne peuvent donc pas continuer après un redémarrage avec la nouvelle clé.
3. Définissez les variables comme ci-dessus, par exemple :

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Redémarrez le serveur, et cherchez cette ligne dans son journal :

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Supprimez `ENCRYPTION_SECRET_PREVIOUS`, et redémarrez encore une fois.
6. Gardez la nouvelle clé dans votre gestionnaire de secrets.

---

## Avec plusieurs nœuds

Un nœud du contrôleur qui a l'ancienne clé ne peut pas lire un secret chiffré avec la nouvelle, et s'il enregistre un identifiant, il l'écrit avec l'ancienne clé. Changez-les donc tous ensemble :

1. Arrêtez les nœuds du contrôleur et le worker.
2. Définissez le nouvel `ENCRYPTION_SECRET` sur tous, et `ENCRYPTION_SECRET_PREVIOUS` sur le worker.
3. Démarrez le worker, et attendez la ligne dans son journal.
4. Démarrez les nœuds du contrôleur.
5. Donnez la nouvelle clé à chaque [runner Node](../../rte/run.html) en mode base de données qui s'enregistre lui-même. Un runner en mode socket n'a besoin de rien.

---

## Si la clé a fuité

Une nouvelle clé protège ce qui est stocké à partir de maintenant, pas ce qui a déjà été copié. Si quelqu'un a pu avoir à la fois l'ancienne clé et la base de données ou une sauvegarde, changez aussi les mots de passe et les jetons eux-mêmes, dans les systèmes auxquels ils appartiennent.
