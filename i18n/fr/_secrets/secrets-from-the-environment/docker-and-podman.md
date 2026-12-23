---
layout: default
title: "Docker et Podman"
parent: "Secrets depuis l'environnement"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker et Podman
{: .no_toc }

Un fichier, la ligne de commande, ou un secret du moteur
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : un conteneur reçoit ses variables à sa création, une nouvelle variable demande donc un nouveau conteneur.

---

## Docker Compose

Le fichier `.env` du projet est transmis à l'application par `env_file` : une ligne dedans suffit. Pour garder les secrets à part, ajoutez un fichier qui leur est propre :

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Gardez les deux fichiers hors de git et lisibles par leur seul propriétaire (`chmod 600`). Compose remplace `$` dans leurs valeurs : mettez entre guillemets simples une valeur qui en contient un.

---

## docker run et podman run

Ajoutez les variables au fichier d'environnement avec lequel démarre le conteneur, comme dans l'[installation Docker](../installation/docker.html) :

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Ici, une valeur est prise exactement comme elle est écrite : ne la mettez donc pas entre guillemets. `-e LDAP_BIND_PASSWORD` sans valeur transmet la variable de votre shell, ce qui garde le mot de passe hors de l'historique du shell.

---

## Secrets Podman

Podman conserve lui-même un secret et peut le transmettre sous forme de variable :

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Secrets Docker Swarm

Swarm monte un secret comme un fichier sous `/run/secrets`. AnsibleForms n'a pas de variables `*_FILE` : un entrypoint à vous lit donc le fichier dans la variable :

```yaml
services:
  app:
    image: ghcr.io/ansibleforms/ansibleforms:7
    secrets:
      - ldap_bind_password
    entrypoint:
      - /bin/sh
      - -c
      - |
        export LDAP_BIND_PASSWORD="$$(cat /run/secrets/ldap_bind_password)"
        exec /usr/bin/tini -- node ./index.js
secrets:
  ldap_bind_password:
    external: true
```

Le double `$$` est la façon dont Compose écrit un `$`. La dernière ligne est l'entrypoint propre à l'image, qui arrête le serveur proprement.

---

## Depuis un gestionnaire de secrets, avec un script

Un script peut lire le secret et démarrer le conteneur, si bien que rien n'est écrit sur le disque :

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

Le moteur conserve les variables d'un conteneur : quiconque peut lancer `docker inspect` peut les lire.
