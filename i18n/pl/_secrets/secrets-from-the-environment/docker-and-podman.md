---
layout: default
title: "Docker i Podman"
parent: "Sekrety ze środowiska"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker i Podman
{: .no_toc }

Plik, wiersz poleceń lub sekret silnika
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: kontener dostaje swoje zmienne przy tworzeniu, więc nowa zmienna wymaga nowego kontenera.

---

## Docker Compose

Plik `.env` projektu jest przekazywany aplikacji przez `env_file`, więc wystarczy dodać w nim wiersz. Aby trzymać sekrety osobno, dodaj dla nich własny plik:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Trzymaj oba pliki poza git, z prawem odczytu tylko dla właściciela (`chmod 600`). Compose zastępuje `$` w ich wartościach: wartość, która zawiera ten znak, ujmij w pojedynczy cudzysłów.

---

## docker run i podman run

Dodaj zmienne do pliku środowiska, z którym uruchamia się kontener, jak w [instalacji Docker](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Tutaj wartość jest brana dokładnie tak, jak ją zapisano, więc nie ujmuj jej w cudzysłów. `-e LDAP_BIND_PASSWORD` bez wartości przekazuje zmienną z twojej powłoki, dzięki czemu hasło nie trafia do historii powłoki.

---

## Sekrety Podmana

Podman sam przechowuje sekret i może przekazać go jako zmienną:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Sekrety Docker Swarm

Swarm montuje sekret jako plik w `/run/secrets`. AnsibleForms nie ma zmiennych `*_FILE`, więc plik do zmiennej wczytuje twój własny entrypoint:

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

Podwójne `$$` to sposób Compose na zapisanie jednego `$`. Ostatni wiersz to własny entrypoint obrazu, który czysto zatrzymuje serwer.

---

## Z menedżera sekretów, skryptem

Skrypt może odczytać sekret i uruchomić kontener, więc nic nie jest zapisywane na dysku:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

Silnik przechowuje zmienne kontenera: kto może uruchomić `docker inspect`, może je odczytać.
