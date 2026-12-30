---
layout: default
title: "Docker et Podman"
parent: "Runner AnsibleForms"
nav_order: 3
translated_from: b93b4be196478a232398c89a3ed6b631145b4d2b
---

# Le runner sur Docker et Podman
{: .no_toc }

Exécuter le runner sur un hôte de conteneurs, ses jobs dans des conteneurs à côté
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Avant de commencer

Le runner démarre un conteneur par job via l'API du moteur, il a donc besoin du socket du moteur et de rien d'autre sur l'hôte.

1. Choisissez-lui un jeton d'au moins 16 caractères comme `RTE_TOKEN` : le contrôleur le garde pour lui une fois qu'il a rejoint.
2. Facultatif : un [jeton d'adhésion](../../runners/list.html#join-tokens) (`afj_...`) comme `RTE_JOIN_TOKEN` approuve le runner immédiatement, la première fois. Sans jeton, un admin l'approuve sous **Connexions > Runners** (voir [Approuver un runner](../../runners/list.html#approving-a-runner)).
3. Donnez-lui un nom avec `RTE_NAME` : sans nom, il s'appelle `rte-<hostname>-<port>`, qui change avec le conteneur.

Le conteneur de chaque job exécute l'image que nomme `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` par défaut : l'hôte la tire s'il ne l'a pas.

---

## Docker

Montez le socket Docker, et donnez à l'utilisateur du runner (uid 1000) le groupe du socket pour qu'il puisse l'ouvrir.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Le volume sur `/app/dist/persistent` contient son spool et son cache de fichiers : gardez-le, pour qu'un runner redémarré reprenne là où il s'était arrêté. Gardez aussi le nom d'hôte : le runner s'en sert pour retrouver les conteneurs de ses jobs, si bien qu'un nouveau conteneur avec un autre nom laisse derrière lui les jobs en cours, qui se terminent comme abandonnés, ou en pause avec des [points de reprise](../../jobs/pausing.html#resuming-after-a-runner-restart). Rien n'a besoin d'atteindre un runner sortant : ne publiez aucun port.

Les conteneurs des jobs tournent sur le réseau par défaut du moteur, pas sur celui du runner : un playbook n'atteint pas les autres services d'un projet Compose par leur nom.

---

## Docker Compose

La même chose sous forme de service, son état sur un volume nommé.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    hostname: af-runner         # fixe : un nouveau conteneur retrouve les jobs du précédent
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # le groupe de /var/run/docker.sock sur l'hôte
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Réglez `RTE_ENGINE=podman` et montez le socket Podman là où le runner le cherche, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Le runner tourne en uid 1000, cet utilisateur doit donc pouvoir ouvrir le socket. Le socket d'un Podman rootless se trouve sous `$XDG_RUNTIME_DIR/podman/podman.sock` : montez plutôt celui-là. Un socket monté ailleurs se nomme avec `RTE_ENGINE_SOCKET`.

---

## Entrant

Un runner entrant écoute sur son `PORT`, et le contrôleur l'y appelle.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Avec `CONTROLLER_URL`, il demande à rejoindre l'instance, et `RTE_URL` est l'adresse que le contrôleur appelle. Sans `CONTROLLER_URL`, il ne fait aucun appel : ajoutez son runner sous **Connexions > Runners**, type AnsibleForms, mode **Entrant**, comme le montre [Entrant](../modes.html#inbound).

En simple `http`, le jeton traverse le réseau en clair, et le runner le signale par un avertissement : gardez-le sur un réseau privé, ou servez le socket en TLS avec [`HTTPS=1`](settings.html#the-runner-itself).

---

## Dossiers de l'hôte dans les jobs

Depuis la 7.9.0, comme les « Paths to expose to isolated jobs » d'AWX, `RTE_JOB_MOUNTS` donne au conteneur de chaque job des dossiers ou des fichiers de l'hôte. C'est une liste séparée par des virgules de `host:container[:ro|rw]`, les deux chemins absolus et en lecture seule sauf `rw`, pour un `ansible.cfg`, des rôles, des collections ou des paquets python gardés sur l'hôte. Un runner avec une entrée erronée ne démarre pas, et dit laquelle :

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Le premier chemin est celui du runner. Dans un conteneur du même moteur, il trouve ses propres montages au premier job et donne au job le dossier de l'hôte derrière le montage sous lequel se trouve ce chemin : ci-dessus, les dossiers du volume `af-runner`. Quand le runner tourne directement sur un hôte, comme [le binaire](#the-binary), ses chemins sont ceux de l'hôte.

`PYTHONPATH`, quand il est réglé sur le runner, atteint aussi chaque job, pour les paquets python montés de cette façon. Sur Kubernetes, le même paramètre monte plutôt des volumes du pod du runner (voir [Les volumes du runner dans les jobs](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## Le binaire

Chaque version d'[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) a des binaires Linux statiques pour amd64 et arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Il lit les mêmes [paramètres](settings.html) depuis son environnement et exécute toujours chaque job dans un conteneur : l'hôte a donc besoin de Docker ou de Podman, et l'utilisateur du binaire doit avoir accès au socket. Il se copie lui-même dans le conteneur de chaque job. Son spool et son cache de fichiers vont par défaut dans des dossiers sous `/app/dist/persistent` : sur un hôte, dirigez `RTE_SPOOL_PATH` et `RTE_CACHE_PATH` vers vos propres dossiers.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` affiche sa version, et `ansibleforms-rte-runner health` vérifie qu'un Runner en marche répond sur son `PORT` et, depuis la 7.14.0, qu'il peut utiliser son moteur.
