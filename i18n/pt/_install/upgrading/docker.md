---
layout: default
title: "Docker"
parent: "Atualizar"
nav_order: 3
translated_from: 7f0a0de4961a6428e3351b49ead98a20b037a8d7
---

# Docker
{: .no_toc }

Atualize um contentor autónomo, sem docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Uma instalação autónoma é atualizada substituindo os seus contentores: obtenha as novas imagens, remova os contentores antigos e inicie novos com os mesmos comandos `run`. Desde a versão 7 existem dois, sempre na mesma versão: o AnsibleForms e o [runner](../rte/runner/docker.html) que executa os playbooks, cada tarefa num contentor próprio. Os seus ficheiros ficam guardados na pasta montada `/app/dist/persistent` e os seus dados no MySQL, por isso ambos são preservados.

---

## Antes de atualizar

Prepare a atualização para poder voltar atrás se algo correr mal:

* **Faça uma cópia de segurança** em **Definições → Cópias de segurança**. A nova versão atualiza o esquema da base de dados no primeiro arranque.
* **Leia o [registo de alterações](../changelog)** das versões entre a sua e a nova.
* **Vai passar para uma nova versão principal?** Siga primeiro [Atualizar para a v7](../upgrade-7.html).
* **Vem da 6.5?** As imagens da 7 correm com o uid 1000 em vez de root: dê a esse utilizador as pastas que monta, uma vez, por exemplo `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh`.
* **Vem da 7.2?** O runner recebe um ficheiro próprio e a aplicação liga-se a ele: consulte primeiro [Da 7.2 para a 7.3](#from-72-to-73).
* **Usa o runner Node?** Um contentor `rte` de `ansibleforms-rte-full` passa para o runner AnsibleForms no [passo 2](#2-replace-the-containers).

---

## Da 7.2 para a 7.3

Até à 7.2.0 o runner Node lia o ficheiro de ambiente da aplicação, com as definições da base de dados, e adicionava-se a si próprio como runner a partir de `RTE_URL`. Isso é o modo base de dados, obsoleto na 7.3.0 e removido na 8.0.0. Desde a 7.3.0 a aplicação liga-se ao runner e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)), e o runner não guarda definições da base de dados. Uma vez, antes do passo 2:

1. Crie `/srv/apps/ansibleforms/rte.env` como faz a [instalação](../installation/docker.html#prepare-the-folders), com `RTE_MODE=inbound`, o mesmo `RTE_TOKEN`, `RTE_FILES=local`, `PORT=8000`, `HTTPS=0`, `RTE_IMAGE` e `RTE_JOB_MOUNTS`. Sem `DB_*`, sem `ENCRYPTION_SECRET`, sem `RTE_URL`
2. Declare o runner nesse modo. Ou adicione o [config seed](../seed/) da instalação, `persistent/seed.yaml` com a credencial AnsibleForms (`url: http://rte:8000`, `password: ${RTE_TOKEN}`) e o runner `rte` (`rte_mode: inbound`), e adicione `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` ao ficheiro de ambiente da aplicação. Ou, sem seed, adicione `CONTROLLER_URL` (o endereço da aplicação) e `RTE_URL=http://rte:8000` ao `rte.env` para o primeiro arranque do runner, e defina `RTE_NAME` com o nome que ele tem em **Ligações → Runners**: o runner inicia sessão com o seu token, e o AnsibleForms passa-o sozinho para o novo modo (consulte [Modos](../rte/modes.html#database-deprecated))

Com o seed, o ficheiro de ambiente da aplicação também contém `RTE_TOKEN`, o mesmo token, já que o seed o lê daí.

---

## 1. Obtenha as novas imagens

Descarregue as imagens mais recentes da tag que executa: o AnsibleForms, o runner e o ambiente de execução em que as suas tarefas correm (`RTE_IMAGE`). O runner só obtém este último quando o host não o tem, por isso obtenha-o de novo aqui:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. Substitua os contentores

Remova os contentores antigos e inicie novos com os comandos `run` da [instalação](../installation/docker.html). A aplicação lê a ligação à base de dados do seu ficheiro de ambiente, com o utilizador de base de dados do AnsibleForms (não o root). O runner lê o seu próprio `rte.env`, sem as definições da base de dados, monta o socket do motor para arrancar os contentores das tarefas, e a aplicação liga-se a ele através de uma rede que os dois contentores partilham:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

Um contentor `rte` arrancado a partir de `ansibleforms-rte-full:7`, como esta página mostrava antes, é o [runner Node](../rte/run.html), obsoleto e removido na 8.0. Para o passar para o runner AnsibleForms, acrescente `RTE_IMAGE` e `RTE_JOB_MOUNTS` ao `rte.env` como mostra a [instalação](../installation/docker.html#prepare-the-folders), e arranque-o com o comando acima. Para manter o runner Node até lá, arranque-o a partir de `ansibleforms-rte-full:7` como antes, sem o socket, com `--stop-timeout 30` para que os seus playbooks possam terminar numa paragem.

Se vem da 6.5, ainda não existe contentor do runner: os comandos `stop` e `rm` só encontram a aplicação. Crie a rede partilhada uma vez com `docker network create ansibleforms` (ou `podman network create ansibleforms`). Tal como faz a [instalação](../installation/docker.html#prepare-the-folders), coloque a ligação à base de dados, o `ENCRYPTION_SECRET`, um `RTE_TOKEN` com pelo menos 16 caracteres e `CONFIG_SEED_PATH` no ficheiro de ambiente da aplicação, e crie o `rte.env` e o config seed. Use as suas próprias pastas onde a sua instalação 6.5 montava outras. O seed adiciona o runner em **Ligações → Runners** como o runner predefinido `rte`; consulte [Atualizar para a v7](../upgrade-7.html#playbooks-run-on-a-runner).

---

## 3. Verifique a atualização

Acompanhe o registo do AnsibleForms enquanto arranca. O primeiro arranque de uma nova versão atualiza o esquema da base de dados:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

O runner escreve o seu próprio registo, que `docker logs rte` mostra. No AnsibleForms, **Ajuda → Acerca de** mostra a versão em execução, e **Observabilidade → Visão geral → Estado** mostra a saúde da base de dados, do esquema e dos outros sistemas de que o AnsibleForms depende.

---

## Reverter

Voltar à **7.11.0 ou mais recente** só precisa da tag antiga: execute novamente o passo 2 com a versão que executava antes, a que **Ajuda → Acerca de** mostrava, em vez de `7`, na imagem do AnsibleForms, na do runner e na das tarefas (`RTE_IMAGE`).

Uma **versão mais antiga** também precisa da cópia de segurança feita antes da atualização (consulte [Voltar a uma versão mais antiga](index.html#going-back-to-an-older-release)):

1. Pare e remova os dois contentores, como faz o passo 2
2. Esvazie a base de dados e carregue a cópia de segurança, sendo `<folder>` a pasta da cópia de segurança e com o utilizador da base de dados do AnsibleForms:

   ```bash
   cd /srv/apps/ansibleforms/persistent
   mysql -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mysql -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

3. Reponha a sua configuração e os seus formulários, e remova a pasta `roles` que a 7.11.0 acrescentou (abaixo da 7.9.0, também `categories` e `constants`):

   ```bash
   sudo cp backups/<folder>/config.yaml config.yaml
   sudo cp -r backups/<folder>/forms/. forms/
   sudo rm -rf roles
   ```

4. Inicie os contentores com a tag da versão antiga

A imagem do runner não tem nenhuma versão anterior à 7.8.0: para uma mais antiga, inicie o [runner Node](../rte/run.html) a partir de `ansibleforms-rte-full` com a mesma versão. A 6.5 não tem runner e corre como root: inicie só a aplicação, com a pasta `ssh` montada em `/root/.ssh`, e retire `CONFIG_SEED_PATH` do seu ficheiro de ambiente, já que a 6.5 recusa o seed da 7. Retire também `ENCRYPTION_SECRET` se o adicionou com a 7.
