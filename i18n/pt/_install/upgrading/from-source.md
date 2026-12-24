---
layout: default
title: "A partir do código-fonte"
parent: "Atualizar"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# A partir do código-fonte
{: .no_toc }

Atualize uma instalação compilada a partir do código-fonte
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Uma instalação compilada a partir do código-fonte é atualizada fazendo checkout da nova versão, compilando-a novamente e reiniciando a aplicação. As suas definições, formulários, playbooks, certificados e registos ficam guardados em `server/persistent`, que o Git e a compilação não alteram.

---

## Antes de atualizar

Prepare a atualização para poder voltar atrás se algo correr mal:

* **Faça uma cópia de segurança** em **Definições → Cópias de segurança**. A nova versão atualiza o esquema da base de dados no primeiro arranque.
* **Leia o [registo de alterações](../changelog)** das versões entre a sua e a nova.
* **Vai passar para uma nova versão principal?** Siga primeiro [Atualizar para a v7](../upgrade-7.html).
* **Verifique a versão do Node.js** com que a nova versão é compilada: `git show <version>:.nvmrc` mostra-a, depois do `git fetch` do passo 1.
* **Instale o cliente MariaDB** (`mariadb-client`, ou `mariadb` em RHEL) se faltar: as cópias de segurança precisam dele, e o AnsibleForms não atualiza a base de dados antes de ter feito uma.
* **Vem da 6.5?** Os playbooks são executados num runner próprio: consulte também [Da 6.5 para a 7](#from-65-to-7).

---

## Da 6.5 para a 7

A 6.5 executava os playbooks dentro da aplicação; a 7 executa-os num runner, um segundo processo. Uma vez, além dos passos abaixo:

1. Antes de parar a 6.5, instale o cliente MariaDB e o `sshpass`, faça a cópia de segurança e guarde uma cópia de toda a pasta `persistent`. A cópia de segurança deixa de fora os playbooks, os certificados e o `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Passe para a versão do Node.js da nova versão, pare a aplicação com `pm2 stop ansibleforms`, e faça os passos 1 e 2 abaixo
3. Antes do primeiro arranque, adicione `RTE_TOKEN` e `CONFIG_SEED_PATH` ao `persistent/.env`, e crie o config seed `persistent/seed.yaml`, ambos como mostra a [instalação](../installation/from-source.html#run)
4. Em vez do passo 3 abaixo, inicie a aplicação e depois o runner pela primeira vez:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Um administrador que ainda tenha a palavra-passe predefinida escolhe uma nova no próximo início de sessão. `ADMIN_PASSWORD` não altera um administrador que já existe.

---

## 1. Obtenha a nova versão

Obtenha as tags das versões e faça checkout da versão que pretende. As tags das versões têm o número da versão, e `git tag` lista-as; o ramo `main` pode conter alterações ainda não lançadas:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Compile novamente

Compile novamente nos mesmos três passos que na instalação. Primeiro compile o client:

```bash
cd client
npm ci
npm run build
```

Depois atualize as dependências do servidor:

```bash
cd ../server
npm ci --omit=dev
```

Por fim copie novamente o client compilado para a pasta `views` do servidor:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Compare o `.env.example`, na raiz do repositório, com o seu `persistent/.env` para incluir as definições que a versão acrescente.

---

## 3. Reinicie

Reinicie a aplicação e o seu runner, o [runner Node](../rte/run.html) (o mesmo servidor com `AF_ROLE=rte`), para carregar o novo código. O esquema da base de dados é atualizado no primeiro arranque:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Se vem da 7.2, o runner corria em modo base de dados, com as definições da base de dados e `RTE_URL`, obsoleto na 7.3.0 e removido na 8.0.0. Inicie-o novamente em modo inbound e declare-o com uma credencial AnsibleForms no seed ou em **Ligações → Runners**, como mostra a [instalação](../installation/from-source.html#run): `pm2 delete ansibleforms-rte`, e depois o seu comando `pm2 start`.

Se executa a aplicação sem PM2, pare o `npm run start` e o processo do runner, e volte a iniciá-los.

---

## 4. Verifique a atualização

Acompanhe o registo da aplicação enquanto arranca:

```bash
pm2 logs ansibleforms
```

A versão, só por si, não diz que a base de dados está atualizada. Isto responde `{"status":"ready"}` assim que estiver, com o endereço e a porta da sua instalação:

```bash
curl -k https://localhost:8443/api/v2/ready
```

No AnsibleForms, **Ajuda → Acerca de** mostra a versão em execução, e **Observabilidade → Visão geral → Estado** mostra a saúde da base de dados, do esquema e dos outros sistemas de que o AnsibleForms depende.

---

## Reverter

Voltar à **7.11.0 ou mais recente** só precisa do código antigo: faça checkout da versão que executava antes, a que **Ajuda → Acerca de** mostrava, com `git checkout <version>`, e depois compile e reinicie como nos passos 2 e 3.

Uma **versão mais antiga** também precisa da cópia de segurança feita antes da atualização (consulte [Voltar a uma versão mais antiga](index.html#going-back-to-an-older-release)):

1. Pare os dois processos com `pm2 stop ansibleforms ansibleforms-rte`, faça checkout da versão antiga e compile-a como no passo 2
2. Esvazie a base de dados e carregue a cópia de segurança, sendo `<folder>` a pasta da cópia de segurança e com o utilizador da base de dados do `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Quando um servidor MySQL com o seu próprio certificado é recusado com `self-signed certificate in certificate chain`, acrescente `--ssl-verify-server-cert=OFF`
3. Reponha a sua configuração e os seus formulários, e remova a pasta `roles` que a 7.11.0 acrescentou (abaixo da 7.9.0, também `categories` e `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Inicie novamente os dois processos com `pm2 restart ansibleforms ansibleforms-rte`

**De volta à 6.5**, que não tem runner e recusa o config seed da 7, remova também o runner antes de iniciar a aplicação: `pm2 delete ansibleforms-rte`, e depois `pm2 save`. Retire `RTE_TOKEN` e `CONFIG_SEED_PATH` do `persistent/.env`, e também `ENCRYPTION_SECRET` se o adicionou com a 7: as palavras-passe da cópia de segurança foram cifradas sem ele.
