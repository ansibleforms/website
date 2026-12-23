---
layout: default
title: "Docker und Podman"
parent: "Secrets aus der Umgebung"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker und Podman
{: .no_toc }

Eine Datei, die Befehlszeile oder ein Secret der Engine
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ein Container erhält seine Variablen, wenn er erstellt wird, daher braucht eine neue Variable einen neuen Container.

---

## Docker Compose

Die Datei `.env` des Projekts wird der App über `env_file` übergeben, eine Zeile darin genügt also. Um die Secrets getrennt zu halten, fügen Sie eine eigene Datei für sie hinzu:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Halten Sie beide Dateien aus Git heraus und nur für ihren Eigentümer lesbar (`chmod 600`). Compose ersetzt `$` in ihren Werten: Setzen Sie einen Wert, der eines enthält, in einfache Anführungszeichen.

---

## docker run und podman run

Fügen Sie die Variablen der Umgebungsdatei hinzu, mit der der Container startet, wie bei der [Docker-Installation](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Hier wird ein Wert genau so übernommen, wie er geschrieben ist, setzen Sie ihn also nicht in Anführungszeichen. `-e LDAP_BIND_PASSWORD` ohne Wert gibt die Variable Ihrer Shell weiter, was das Passwort aus dem Verlauf der Shell heraushält.

---

## Podman-Secrets

Podman bewahrt ein Secret selbst auf und kann es als Variable übergeben:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Docker-Swarm-Secrets

Swarm hängt ein Secret als Datei unter `/run/secrets` ein. AnsibleForms hat keine `*_FILE`-Variablen, daher liest ein eigener Entrypoint die Datei in die Variable ein:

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

Mit dem doppelten `$$` schreibt man in Compose ein `$`. Die letzte Zeile ist der eigene Entrypoint des Images, der den Server sauber stoppt.

---

## Aus einem Secret-Manager, mit einem Skript

Ein Skript kann das Secret lesen und den Container starten, sodass nichts auf die Festplatte geschrieben wird:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

Die Engine bewahrt die Variablen eines Containers auf: Wer `docker inspect` ausführen darf, kann sie lesen.
