---
layout: default
title: "Docker e Podman"
parent: "Segredos do ambiente"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker e Podman
{: .no_toc }

Um ficheiro, a linha de comandos, ou um segredo do motor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: um contentor recebe as suas variáveis quando é criado, por isso uma variável nova exige um contentor novo.

---

## Docker Compose

O ficheiro `.env` do projeto é passado à aplicação por `env_file`, por isso basta uma linha nele. Para manter os segredos à parte, acrescente um ficheiro próprio para eles:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Mantenha ambos os ficheiros fora do git e legíveis só pelo seu dono (`chmod 600`). O Compose substitui `$` nos seus valores: ponha entre plicas um valor que o contenha.

---

## docker run e podman run

Acrescente as variáveis ao ficheiro de ambiente com que o contentor arranca, como na [instalação com Docker](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Aqui um valor é tomado exatamente como está escrito, por isso não ponha aspas à volta dele. `-e LDAP_BIND_PASSWORD` sem valor passa a variável da sua shell, o que mantém a palavra-passe fora do histórico da shell.

---

## Segredos do Podman

O próprio Podman guarda um segredo e pode entregá-lo como variável:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Segredos do Docker Swarm

O Swarm monta um segredo como um ficheiro em `/run/secrets`. O AnsibleForms não tem variáveis `*_FILE`, por isso um entrypoint seu lê o ficheiro para a variável:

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

O `$$` duplo é a forma de o Compose escrever um `$`. A última linha é o entrypoint da própria imagem, que para o servidor de forma limpa.

---

## A partir de um gestor de segredos, com um script

Um script pode ler o segredo e arrancar o contentor, para que nada seja escrito no disco:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

O motor guarda as variáveis de um contentor: quem puder executar `docker inspect` pode lê-las.
