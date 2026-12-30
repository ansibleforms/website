---
layout: default
title: "Docker Compose"
parent: "Atualizar"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Atualize uma instalação feita com o projeto docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

O projeto docker-compose executa três contentores: MySQL (`mysqldb`), AnsibleForms (`app`) e o [runner](../rte/runner/) que executa os playbooks (`rte`), que arranca cada tarefa num contentor próprio. O AnsibleForms, o runner e a imagem das tarefas (`RTE_IMAGE`) usam a tag de imagem `7`, que aponta sempre para a versão 7.x mais recente. Uma atualização volta a obter as imagens e recria os contentores cuja imagem mudou. Tudo o que tem de persistir é guardado na pasta `data` e é preservado.

---

## Antes de atualizar

Prepare a atualização para poder voltar atrás se algo correr mal:

* **Faça uma cópia de segurança** em **Definições → Cópias de segurança**. A nova versão atualiza o esquema da base de dados no primeiro arranque.
* **Guarde uma cópia de `docker-compose.yml`, `.env` e `data/seed.yaml`**, fora da pasta do projeto: uma [reversão](#roll-back) precisa deles.
* **Leia o [registo de alterações](../changelog)** das versões entre a sua e a nova.
* **Vai passar para uma nova versão principal?** Siga primeiro [Atualizar para a v7](../upgrade-7.html).
* **Vem da 6.5?** O projeto recebe um runner, novas definições e outro utilizador para os seus ficheiros: consulte primeiro [Da 6.5 para a 7](#from-65-to-7).
* **Vem da 7.6 ou anterior, 6.5 incluída?** O MySQL do projeto passa da 8.4 para a 9.7: consulte [Da 7.6 para a 7.7](#from-76-to-77) antes de usar o novo `docker-compose.yml`.
* **Vem da 7.2?** Atualize `docker-compose.yml` e `data/seed.yaml` em conjunto: consulte primeiro [Da 7.2 para a 7.3](#from-72-to-73).
* **Vem da 7.8 ou anterior?** O runner executa cada job num contentor próprio: veja [Da 7.8 para a 7.9](#from-78-to-79).
* **Vem da 7.9, da 7.10 ou da 7.11?** Use o novo `docker-compose.yml`: a partir da 7.12.0, as tarefas podem escrever em `data/ansible/roles` e `data/ansible/collections`, de que precisa o playbook de exemplo que instala a partir do Galaxy.

---

## Da 6.5 para a 7

O projeto 6.x, no seu ramo `release/6.x`, não tem runner, corre como root e liga-se ao MySQL como root. Faça estes passos uma vez, na pasta do projeto, antes de arrancar a 7:

1. Faça os passos 1 a 3 de [Da 7.6 para a 7.7](#from-76-to-77), enquanto o MySQL ainda executa a 8.4
2. Obtenha `docker-compose.yml` e `data/seed.yaml` do ramo `main` do repositório, e mantenha o seu `.env` e a sua pasta `data`. O seed declara o runner; sem ele a aplicação recusa-se a arrancar
3. No `.env`, altere `HOME_DIR=/root` para `HOME_DIR=/home/node`. Os contentores montam aí `data/ssh` e `data/git`; com o valor antigo o AnsibleForms cria uma nova chave SSH, e os seus servidores e repositórios recusam-na
4. Acrescente ao `.env` as definições de que a 7 precisa: a palavra-passe de root do MySQL (a que `MYSQLDB_PASSWORD` contém quando `MYSQLDB_USER` é `root`), um token com pelo menos 16 caracteres e o motor do runner:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. As imagens da 7 correm com o uid 1000 em vez de root. Crie as pastas que a 7 acrescenta e depois dê a esse utilizador toda a pasta `data`, exceto os ficheiros do MySQL:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Depois obtenha as imagens e arranque como abaixo. O primeiro arranque passa as ligações AWX para **Ligações → Runners**, as definições de email para um canal de email, e as funções, as categorias e as constantes do `config.yaml` para pastas próprias. Um administrador que ainda tenha a palavra-passe predefinida escolhe uma nova no próximo início de sessão.

---

## Da 7.2 para a 7.3

Até à 7.2.0 o serviço `rte`, então o runner Node, recebia as definições da base de dados e o seu runner, declarado em `data/seed.yaml`, corria em modo base de dados, obsoleto na 7.3.0 e removido na 8.0.0. Desde a 7.3.0 a aplicação liga-se ao runner em `http://rte:8000` e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)), e o runner não guarda definições da base de dados. Obtenha os dois ficheiros do ramo `main` do repositório, mantendo o seu `.env`:

| Ficheiro | O que muda |
|---|---|
| `docker-compose.yml` | O serviço `rte` deixa de ler o `.env`: recebe `RTE_MODE=inbound`, `RTE_TOKEN` e `RTE_FILES=local`, e nenhum `DB_*` |
| `data/seed.yaml` | Uma credencial AnsibleForms `rte`, com `url: http://rte:8000` e `password: ${RTE_TOKEN}`, e o runner `rte` com `rte_mode: inbound` e `credential: rte` |

Altere os dois. Só com o novo ficheiro de compose, o seed mantém o runner `rte` em modo base de dados: a aplicação chama o runner como se fosse um da 7.2, ao que o novo runner não responde, e nenhum playbook é executado. Um seed que alterou por si precisa da mesma credencial e do mesmo `rte_mode`.

Um runner que o seed criou continua gerido, só de leitura em **Ligações → Runners**, mesmo depois de remover `CONFIG_SEED_PATH`: só um seed aplicado liberta um runner que já não declara. Por isso mantenha o seed e defina aí o `rte_mode`, em vez de remover `CONFIG_SEED_PATH` para alterar o runner à mão.

O [instalador](../installation/installer.html#upgrade) faz isto sozinho: a sua atualização substitui `docker-compose.yml`, e `data/seed.yaml` quando é um fornecido pelo repositório, sem alterações. Um alterado à mão é mantido, e o novo é guardado ao lado.

---

## Da 7.6 para a 7.7

A partir da 7.7.0, o `docker-compose.yml` do projeto executa o MySQL 9.7, a versão LTS a seguir à 8.4. O MySQL atualiza os seus próprios ficheiros no primeiro arranque, depois de fazer estes passos enquanto ainda executa a 8.4:

1. Faça uma cópia de segurança da base de dados, como antes de qualquer atualização
2. Liste os utilizadores que ainda iniciam sessão com `mysql_native_password`, que o MySQL 9 já não tem, e passe cada um deles para `caching_sha2_password` com a sua própria palavra-passe:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Remova a linha `mysql_native_password=ON` de `data/mysql/my.cnf`: o MySQL 9 recusa-se a arrancar com ela
4. Use o novo `docker-compose.yml`, e depois obtenha as imagens e arranque como abaixo

O [instalador](../installation/installer.html#upgrade) faz estes passos sozinho, para o root e o utilizador da aplicação.

---

## Da 7.8 para a 7.9

A partir da 7.9.0 o serviço `rte` é o [runner AnsibleForms](../rte/runner/), em vez do runner Node: arranca cada tarefa num contentor próprio, a partir de `RTE_IMAGE`, através do socket do motor. Use o `docker-compose.yml` do ramo `main` do repositório, mantendo o seu `.env`:

* Acrescente `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` e `RTE_USER` ao seu `.env`, como o `.env` do repositório os tem
* Defina `ENGINE_SOCKET_GID` com o grupo do socket do motor no seu host, não com o `0` do repositório. Com o grupo errado todas as tarefas falham com `permission denied` em `/run/engine.sock`. Um runner da 7.14.0 ou posterior aparece então como não saudável, e o seu registo indica o grupo a definir; um mais antigo parece saudável:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Crie as pastas que as tarefas montam antes de a primeira tarefa ser executada. O Docker cria como root uma que falte, e então os uploads, os ficheiros de variáveis e o `pip install` falham com `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Um job vê os seus playbooks e estes de `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` e `uploads`
* Os outros ficheiros de `data` que um playbook lê vão para o seu repositório ou para [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

O [instalador](../installation/installer.html#upgrade) escreve o novo ficheiro compose e acrescenta essas definições ao `.env` sozinho. Os jobs leem `vars` e `uploads` mas não os podem alterar, e um ficheiro de `data` que os seus playbooks leem fora dessas pastas continua a precisar do seu repositório ou de `RTE_JOB_MOUNTS`.

---

## 1. Obtenha as novas imagens

Descarregue as imagens mais recentes das tags em `docker-compose.yml`:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. Recrie os contentores

Inicie novamente o projeto; os contentores cuja imagem mudou são recriados:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

O MySQL atualiza os seus ficheiros quando a sua versão muda, o que pode demorar minutos num disco lento. Quando entretanto o comando termina com `container af_db is unhealthy`, acompanhe `sudo docker compose logs -f mysqldb` até estar `ready for connections`, e depois execute-o novamente.

---

## 3. Verifique a atualização

Acompanhe o registo do AnsibleForms enquanto arranca. O primeiro arranque de uma nova versão atualiza o esquema da base de dados, e a aplicação liga-se ao runner assim que estiver ativa:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

No AnsibleForms, **Ajuda → Acerca de** mostra a versão em execução, e **Observabilidade → Visão geral → Estado** mostra a saúde da base de dados, do esquema e dos outros sistemas de que o AnsibleForms depende.

---

## Reverter

Voltar à **7.11.0 ou mais recente** só precisa das tags antigas: fixe a versão que executava antes, a que **Ajuda → Acerca de** mostrava, na imagem do AnsibleForms, na imagem do runner e em `RTE_IMAGE` em `docker-compose.yml`, em vez de `7`, e execute novamente o passo 2. Volte a colocar as tags em `7` para voltar a receber atualizações.

Uma **versão mais antiga** também precisa dos seus ficheiros e da cópia de segurança de volta (consulte [Voltar a uma versão mais antiga](index.html#going-back-to-an-older-release)):

1. Encontre a cópia de segurança feita antes da atualização. A que o próprio AnsibleForms fez tem como descrição *Before the upgrade to* e a nova versão:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Pare a aplicação e o runner, e deixe o MySQL em execução:

   ```bash
   sudo docker compose stop app rte
   ```

3. Esvazie a base de dados e carregue a cópia de segurança, sendo `<folder>` a pasta da cópia de segurança:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Reponha a sua configuração e os seus formulários, e remova a pasta `roles` que a 7.11.0 acrescentou (abaixo da 7.9.0, também `categories` e `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Reponha o `docker-compose.yml`, o `.env` e o `data/seed.yaml` que guardou (o repositório também os marca com a tag `v<version>`, a partir da 7.3.0), e fixe a versão antiga em vez da tag da versão principal. Quando a atualização passou o MySQL para a 9.7, altere a imagem do MySQL do ficheiro antigo para `mysql:9.7`: a 8.4 não arranca com os ficheiros atualizados
6. Arranque o projeto. `--remove-orphans` remove o contentor do runner quando o ficheiro antigo não tem nenhum, como na 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

Da 7.8.0 à 7.10.x pode manter o que foi guardado depois da atualização: salte o passo 3. As funções, as categorias e as constantes são então as da cópia de segurança. A imagem do runner não tem nenhuma versão anterior à 7.8.0: um `docker-compose.yml` mais antigo executa o seu serviço `rte` a partir de `ansibleforms-rte-full`.

**VÍDEO**: [Como atualizar o AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
