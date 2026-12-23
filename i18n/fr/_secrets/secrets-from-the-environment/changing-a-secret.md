---
layout: default
title: "Changer un secret"
parent: "Secrets depuis l'environnement"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Changer un secret
{: .no_toc }

Donner une nouvelle valeur au serveur, et faire en sorte qu'il l'utilise
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : le serveur ne lit son environnement qu'au démarrage, une nouvelle valeur demande donc un redémarrage.

---

## Les étapes

Un dépôt git demande aussi un pull après le redémarrage :

1. Changez la valeur là où elle est conservée : le gestionnaire de secrets, le `Secret` ou le fichier.
2. [Redémarrez le serveur](#restarting-the-server).
3. Le seed de configuration est appliqué au démarrage. Pour un dépôt git, utilisez **Pull** sur le dépôt, ou attendez son prochain pull.

---

## Redémarrer le serveur

La façon de redémarrer dépend de l'endroit où tourne le serveur :

| Où | Commande |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker ou Podman | Supprimez le conteneur et lancez-le à nouveau : un simple redémarrage garde les anciennes variables |
| Installation native | `sudo systemctl restart ansibleforms` |

Un `Secret` qui change ne redémarre pas les pods qui le lisent sous forme de variables, quel que soit celui qui l'a changé. Avec plusieurs nœuds d'application, redémarrez-les tous.
