---
layout: default
title: "Docker e Podman"
parent: "Runner AnsibleForms"
nav_order: 3
translated_from: b93b4be196478a232398c89a3ed6b631145b4d2b
---

# O runner em Docker e Podman
{: .no_toc }

Executar o runner num host de contentores, com as suas tarefas em contentores ao lado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Antes de começar

O runner arranca um contentor por tarefa através da API do motor, por isso precisa do socket do motor e de nada mais do host.

1. Escolha-lhe um token, de pelo menos 16 caracteres, como `RTE_TOKEN`: o controlador guarda-o para ele quando adere.
2. Opcionalmente, tenha um [token de adesão](../../runners/list.html#join-tokens) (`afj_...`) como `RTE_JOIN_TOKEN`: aprova o runner de imediato, da primeira vez. Sem ele, um administrador aprova-o em **Ligações > Runners** (consulte [Aprovar um runner](../../runners/list.html#approving-a-runner)).
3. Dê-lhe um nome com `RTE_NAME`: sem ele chama-se `rte-<hostname>-<port>`, que muda com o contentor.

O contentor de cada tarefa corre a imagem que `RTE_IMAGE` indica, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por predefinição: o host obtém-na quando não a tem.

---

## Docker

Monte o socket do Docker, e dê ao utilizador do runner (uid 1000) o grupo do socket para que o possa abrir.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

O volume em `/app/dist/persistent` guarda o seu spool e a sua cache de ficheiros: mantenha-o, para que um runner reiniciado continue a ler onde parou. Mantenha também o nome de host: é por ele que o runner encontra os contentores das suas tarefas, por isso um contentor novo com outro nome deixa para trás as tarefas em execução, que terminam como abandonadas, ou em pausa com [pontos de controlo](../../jobs/pausing.html#resuming-after-a-runner-restart). Nada precisa de chegar a um runner de saída: não publique nenhuma porta.

Os contentores das tarefas correm na rede predefinida do motor, não na do próprio runner: um playbook não chega aos outros serviços de um projeto Compose pelos seus nomes.

---

## Docker Compose

O mesmo como serviço, com o seu estado num volume com nome.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    hostname: af-runner         # fixo: um contentor novo encontra as tarefas do anterior
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Defina `RTE_ENGINE=podman` e monte o socket do Podman onde o runner o procura, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --hostname af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

O runner corre como uid 1000, por isso esse utilizador tem de conseguir abrir o socket. O socket de um Podman sem root está em `$XDG_RUNTIME_DIR/podman/podman.sock`: monte esse em vez do outro. Um socket montado noutro sítio indica-se com `RTE_ENGINE_SOCKET`.

---

## Entrada

Um runner de entrada escuta na sua `PORT`, e o controlador liga-se a ele aí.

```bash
docker run -d --name af-runner --hostname af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Com `CONTROLLER_URL` pede para aderir, e `RTE_URL` é o endereço a que o controlador se liga. Sem `CONTROLLER_URL` não faz nenhuma chamada: adicione o seu runner em **Ligações > Runners**, tipo AnsibleForms, modo **Entrada**, como mostra [Entrada](../modes.html#inbound).

Por `http` simples, o token atravessa a rede sem cifragem, e o runner avisa disso: mantenha-o numa rede privada, ou sirva o socket por TLS com [`HTTPS=1`](settings.html#the-runner-itself).

---

## Pastas do host nas tarefas

A partir da 7.9.0, como os "Paths to expose to isolated jobs" do AWX, `RTE_JOB_MOUNTS` dá ao contentor de cada tarefa pastas ou ficheiros do host. É uma lista separada por vírgulas de `host:container[:ro|rw]`, com ambos os caminhos absolutos e só de leitura salvo `rw`, para um `ansible.cfg`, roles, coleções ou pacotes python guardados no host. Um runner com uma entrada errada não arranca, e indica qual:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

O primeiro caminho é o do próprio runner. Num contentor do mesmo motor, encontra as suas próprias montagens na primeira tarefa e dá à tarefa a pasta do host por trás da montagem em que esse caminho está: acima, as pastas do volume `af-runner`. Executado diretamente num host, como [o binário](#the-binary), os caminhos do runner são os do host.

`PYTHONPATH`, quando está definida no runner, também chega a cada tarefa, para pacotes python montados desta forma. Em Kubernetes a mesma definição monta antes volumes do pod do runner (consulte [Os volumes do runner nas tarefas](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## O binário

Cada release de [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) tem binários Linux estáticos para amd64 e arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Lê as mesmas [definições](settings.html) do seu ambiente e continua a executar cada tarefa num contentor, por isso o host precisa de Docker ou Podman, e o utilizador do binário precisa de acesso ao socket. Copia-se a si próprio para o contentor de cada tarefa. O seu spool e a sua cache de ficheiros ficam por predefinição em pastas sob `/app/dist/persistent`: num host, aponte `RTE_SPOOL_PATH` e `RTE_CACHE_PATH` para pastas suas.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` imprime a sua versão, e `ansibleforms-rte-runner health` verifica que um Runner em execução responde na sua `PORT` e, a partir da 7.14.0, que consegue usar o seu motor.
