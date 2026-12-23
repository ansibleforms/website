---
layout: default
title: "Docker en Podman"
parent: "Geheimen uit de omgeving"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker en Podman
{: .no_toc }

Een bestand, de opdrachtregel of een secret van de engine
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: een container krijgt zijn variabelen wanneer hij wordt aangemaakt, dus een nieuwe variabele vraagt een nieuwe container.

---

## Docker Compose

Het bestand `.env` van het project wordt via `env_file` aan de app doorgegeven, dus een regel daarin is genoeg. Wil je de geheimen apart houden, voeg dan een eigen bestand ervoor toe:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Houd beide bestanden buiten git en alleen leesbaar voor hun eigenaar (`chmod 600`). Compose vervangt `$` in hun waarden: zet een waarde waar die in voorkomt tussen enkele aanhalingstekens.

---

## docker run en podman run

Voeg de variabelen toe aan het omgevingsbestand waarmee de container start, zoals in de [Docker-installatie](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Hier wordt een waarde precies overgenomen zoals ze er staat, dus zet er geen aanhalingstekens omheen. `-e LDAP_BIND_PASSWORD` zonder waarde geeft de variabele van je shell door, zodat het wachtwoord niet in de geschiedenis van de shell komt.

---

## Podman-secrets

Podman bewaart zelf een secret en kan het als variabele doorgeven:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Docker Swarm-secrets

Swarm koppelt een secret als bestand onder `/run/secrets`. AnsibleForms heeft geen `*_FILE`-variabelen, dus een eigen entrypoint leest het bestand in de variabele in:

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

Met het dubbele `$$` schrijf je in Compose één `$`. De laatste regel is het eigen entrypoint van het image, dat de server netjes stopt.

---

## Uit een geheimenbeheerder, met een script

Een script kan het geheim lezen en de container starten, zodat er niets naar de schijf wordt geschreven:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

De engine bewaart de variabelen van een container: wie `docker inspect` mag uitvoeren, kan ze lezen.
