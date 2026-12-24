---
layout: default
title: "Paramètres"
parent: "Builder AnsibleForms"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Paramètres
{: .no_toc }

Les variables d'environnement du builder, et les constructions en parallèle
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce que lit un builder à son démarrage, et combien de constructions il exécute à la fois.

---

## Paramètres

Chaque paramètre est une variable d'environnement du conteneur du builder ; seuls `CONTROLLER_URL` et `RTE_TOKEN` sont obligatoires.

| Variable | Ce qu'elle règle |
|---|---|
| `CONTROLLER_URL` | L'adresse du contrôleur, telle que les gens l'ouvrent |
| `RTE_NAME` | Son nom sous **Builders** (par défaut `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Le jeton de son identifiant, d'au moins 16 caractères |
| `RTE_JOIN_TOKEN` | Seulement pour un builder non ajouté d'abord sous **Builders** : un jeton d'adhésion qui l'approuve la première fois |
| `CONTROLLER_TLS_VERIFY` | `0` accepte le certificat auto-signé du contrôleur, dans un réseau de confiance uniquement |
| `NODE_EXTRA_CA_CERTS` | Un fichier PEM avec la CA qui a signé le certificat du contrôleur, pour une CA privée |
| `BUILDKIT_HOST` | Un autre BuildKit avec lequel construire ; vide, son propre BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Sous Podman rootless uniquement : le snapshotter de son buildkitd (`overlayfs`), `native` ou `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Son spool, les fichiers de ses constructions et le cache de BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Combien de constructions il exécute à la fois (1), tant que **Nombre max. de builds simultanés** de sa page reste inchangé |
| `HTTPS_PROXY`, `NO_PROXY` | Le proxy par lequel il appelle le contrôleur. Les étapes d'une construction (`apt-get`, `pip`, `ansible-galaxy`) ne le reçoivent pas : il leur faut leur propre accès vers l'extérieur |
| `PORT` | Son `/live` et son `/ready` (8000) |
| `LISTEN_HOST` | L'adresse sur laquelle écoutent `/live` et `/ready` (toutes, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (par défaut), `warning` ou `error` |

---

## Constructions en parallèle

Par défaut, un builder exécute une construction à la fois ; les autres attendent une place libre comme jobs en cours, et échouent après `RTE_QUEUE_MINUTES` (60 par défaut). Pour construire en parallèle, ajoutez des builders, ou augmentez **Nombre max. de builds simultanés** dans l'onglet **Paramètres** du builder (Connexions > Builders > le builder), sur un hôte doté du CPU, de la mémoire et du disque nécessaires : chaque construction télécharge ses images de base et installe ses collections et paquets, et l'autre architecture tourne sous QEMU, bien plus lentement. Le champ affiche 1, ou le `BUILDER_MAX_JOBS` propre au builder s'il en définit un ; un nombre enregistré là l'emporte sur `BUILDER_MAX_JOBS` et parvient aussitôt au builder, sans redémarrage.

---

## La page du builder

Un builder de **Paramètres > Connexions > Builders** s'ouvre sur sa propre page, avec **Tester la connexion**, **Supprimer** et **Enregistrer** en haut :

| Onglet | Ce qu'il contient |
|---|---|
| Détails | Son nom, sa description, sa connexion et sa version, puis **Activé** : désactivé, aucune construction ne lui est confiée, et il reste connecté |
| Paramètres | **Nombre max. de builds simultanés** |
| Identifiants | L'identifiant AnsibleForms dont le jeton lui sert à se connecter |
| Builds | Les constructions qu'il a exécutées, chacune avec son image, la référence sous laquelle elle a été poussée et son statut ; une ligne ouvre le job de la construction |

Une construction part vers le builder en ligne qui a le moins de constructions en cours, et elle est refusée quand aucun n'est en ligne.
