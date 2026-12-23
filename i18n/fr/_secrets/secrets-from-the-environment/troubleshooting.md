---
layout: default
title: "Dépannage"
parent: "Secrets depuis l'environnement"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Dépannage
{: .no_toc }

Une variable absente, refusée ou différente de ce que vous attendez
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : les messages du seed sont dans le journal du serveur, ceux d'un dépôt dans la sortie de son pull.

---

## Les messages

Le message nomme la variable ou le champ :

| Message | Que faire |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | Dans le seed : définissez la variable là où tourne l'application, et redémarrez celle-ci. Une valeur vide compte comme définie |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | La même chose, pour une entrée d'un dépôt : définissez-la, redémarrez, et refaites un pull |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Remplacez le secret en clair par une variable, et changez ce secret, puisque git garde son historique |
| `it references DB_PASSWORD, the server's own` | Utilisez une variable d'un autre nom : un dépôt ne lit jamais celles du serveur lui-même |

---

## La variable est-elle là ?

Ces commandes disent si une variable est arrivée au serveur, sans montrer sa valeur :

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## La valeur est définie, mais la connexion échoue

La valeur arrivée n'est probablement pas celle que vous avez saisie :

| Où elle est définie | Ce qu'il faut vérifier |
|---|---|
| Un `env_file` de Compose | Un `$` dans la valeur est remplacé : mettez la valeur entre guillemets simples |
| Un fichier pour `docker run --env-file` | Les guillemets font partie de la valeur : ne les mettez pas |
| Un `Secret` Kubernetes créé à partir d'un fichier ou avec `base64` | Un saut de ligne à la fin fait partie de la valeur : utilisez `--from-literal`, ou `printf '%s'` au lieu de `echo` |
| Partout, après une modification | Le serveur a encore l'ancienne valeur : [redémarrez-le](changing-a-secret.html#restarting-the-server) |
