---
layout: default
title: "Docker e Podman"
parent: "Segreti dall'ambiente"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker e Podman
{: .no_toc }

Un file, la riga di comando, o un secret del motore
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: un container riceve le sue variabili quando viene creato, quindi una nuova variabile richiede un nuovo container.

---

## Docker Compose

Il file `.env` del progetto viene passato all'app da `env_file`, quindi basta aggiungervi una riga. Per tenere separati i segreti, aggiungi un file apposito:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Tieni entrambi i file fuori da git e leggibili solo dal loro proprietario (`chmod 600`). Compose sostituisce `$` nei loro valori: metti tra apici singoli un valore che ne contiene uno.

---

## docker run e podman run

Aggiungi le variabili al file d'ambiente con cui si avvia il container, come nell'[installazione Docker](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Qui un valore viene preso esattamente com'è scritto, quindi non metterlo tra virgolette o apici. `-e LDAP_BIND_PASSWORD` senza valore passa la variabile della tua shell, il che tiene la password fuori dalla cronologia della shell.

---

## Secret di Podman

Podman conserva da sé un secret e può passarlo come variabile:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Secret di Docker Swarm

Swarm monta un secret come file in `/run/secrets`. AnsibleForms non ha variabili `*_FILE`, quindi serve un tuo entrypoint che legga il file nella variabile:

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

Il doppio `$$` è il modo di Compose di scrivere un solo `$`. L'ultima riga è l'entrypoint dell'immagine stessa, che arresta il server in modo pulito.

---

## Da un gestore di segreti, con uno script

Uno script può leggere il segreto e avviare il container, così nulla viene scritto sul disco:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

Il motore conserva le variabili di un container: chiunque possa eseguire `docker inspect` può leggerle.
