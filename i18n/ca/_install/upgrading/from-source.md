---
layout: default
title: "Des del codi font"
parent: "Actualització"
nav_order: 5
translated_from: 8472071e9dd92026454870d8159ef3c1039cdad0
---

# Des del codi font
{: .no_toc }

Actualitza una instal·lació compilada des del codi font
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Una instal·lació compilada des del codi font s'actualitza obtenint la versió nova, tornant-la a compilar i reiniciant l'aplicació. La teva configuració, els formularis, els playbooks, els certificats i els registres es desen a `server/persistent`, que ni Git ni la compilació modifiquen.

---

## Abans d'actualitzar

Prepara l'actualització de manera que puguis tornar enrere si alguna cosa va malament:

* **Fes una còpia de seguretat** a **Configuració → Còpies de seguretat**. La versió nova actualitza l'esquema de la base de dades en el primer inici.
* **Llegeix el [registre de canvis](../changelog)** de les versions entre la teva i la nova.
* **Passes a una versió major nova?** Segueix primer [Actualitzar a la v7](../upgrade-7.html).
* **Comprova la versió de Node.js** amb què es compila la versió nova: `git show <version>:.nvmrc` la mostra, després del `git fetch` del pas 1.
* **Instal·la el client de MariaDB** (`mariadb-client`, o `mariadb` a RHEL) si hi falta: les còpies de seguretat el necessiten, i AnsibleForms no actualitza la base de dades abans d'haver-ne fet una.
* **Vens de la 6.5?** Els playbooks s'executen en un runner propi: consulta també [De la 6.5 a la 7](#from-65-to-7).

---

## De la 6.5 a la 7

La 6.5 executava els playbooks dins de l'aplicació; la 7 els executa en un runner, un segon procés. Una sola vegada, a més dels passos de sota:

1. Abans d'aturar la 6.5, instal·la el client de MariaDB i `sshpass`, fes la còpia de seguretat i desa una còpia de tota la carpeta `persistent`. La còpia de seguretat deixa fora els playbooks, els certificats i `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Passa a la versió de Node.js de la versió nova, atura l'aplicació amb `pm2 stop ansibleforms`, i fes els passos 1 i 2 de sota
3. Abans del primer inici, afegeix `RTE_TOKEN` i `CONFIG_SEED_PATH` a `persistent/.env`, i crea el config seed `persistent/seed.yaml`, tots dos com mostra la [instal·lació](../installation/from-source.html#run)
4. En lloc del pas 3 de sota, inicia l'aplicació i després, per primera vegada, el runner:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Un administrador que encara tingui la contrasenya predeterminada en tria una de nova en el pròxim inici de sessió. `ADMIN_PASSWORD` no canvia un administrador que ja existeix.

---

## 1. Obtén la versió nova

Obtén les etiquetes de les versions i fes checkout de la versió que vulguis. Les etiquetes de versió porten el número de versió, i `git tag` les llista; la branca `main` pot contenir canvis que encara no s'han publicat:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Torna a compilar

Torna a compilar amb els mateixos tres passos que en la instal·lació. Primer torna a compilar el client:

```bash
cd client
npm ci
npm run build
```

Després actualitza les dependències del servidor:

```bash
cd ../server
npm ci --omit=dev
```

Finalment torna a copiar el client compilat a la carpeta `views` del servidor:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Compara `.env.example`, a l'arrel del repositori, amb el teu `persistent/.env` per incorporar qualsevol paràmetre que afegeixi la versió.

---

## 3. Reinicia

Reinicia l'aplicació i el seu runner, el [runner de Node](../rte/run.html) (el mateix servidor amb `AF_ROLE=rte`), per carregar el codi nou. L'esquema de la base de dades s'actualitza en el primer inici:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Si vens de la 7.2, el runner s'executava en mode database, amb la configuració de la base de dades i `RTE_URL`, obsolet a la 7.3.0 i eliminat a la 8.0.0. Torna'l a iniciar en mode inbound, i declara'l amb una credencial AnsibleForms al seed o a **Connexions → Runners**, com mostra la [instal·lació](../installation/from-source.html#run): `pm2 delete ansibleforms-rte`, i després la seva ordre `pm2 start`.

Si executes l'aplicació sense PM2, atura `npm run start` i el procés del runner, i torna'ls a iniciar.

---

## 4. Comprova l'actualització

Segueix el registre de l'aplicació mentre s'inicia:

```bash
pm2 logs ansibleforms
```

La versió per si sola no diu que la base de dades estigui actualitzada. Això respon `{"status":"ready"}` quan ho està, amb l'adreça i el port de la teva instal·lació:

```bash
curl -k https://localhost:8443/api/v2/ready
```

A AnsibleForms, **Ajuda → Quant a** mostra la versió que s'està executant, i **Observabilitat → Visió general → Estat** mostra la salut de la base de dades, de l'esquema i dels altres sistemes dels quals depèn AnsibleForms.

---

## Tornar enrere

Tornar a la **7.11.0 o a una de més nova** només demana el codi antic: fes checkout de la versió que executaves abans, la que mostrava **Ajuda → Quant a**, amb `git checkout <version>`, i després torna a compilar i reinicia com als passos 2 i 3.

Una **versió anterior** també necessita la còpia de seguretat feta abans de l'actualització (consulta [Tornar a una versió anterior](index.html#going-back-to-an-older-release)):

1. Atura tots dos processos amb `pm2 stop ansibleforms ansibleforms-rte`, fes checkout de la versió antiga i torna-la a compilar com al pas 2
2. Buida la base de dades i carrega la còpia de seguretat, on `<folder>` és la carpeta de la còpia, amb l'usuari de base de dades de `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Si es rebutja un servidor MySQL amb el seu propi certificat amb `self-signed certificate in certificate chain`, afegeix `--ssl-verify-server-cert=OFF`
3. Torna a posar la seva configuració i els seus formularis, i suprimeix la carpeta `roles` que va afegir la 7.11.0 (per sota de la 7.9.0, també `categories` i `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Torna a iniciar tots dos processos amb `pm2 restart ansibleforms ansibleforms-rte`

**Per tornar a la 6.5**, que no té runner i rebutja el config seed de la 7, suprimeix també el runner abans d'iniciar l'aplicació: `pm2 delete ansibleforms-rte`, i després `pm2 save`. Treu `RTE_TOKEN` i `CONFIG_SEED_PATH` de `persistent/.env`, i també `ENCRYPTION_SECRET` si el vas afegir amb la 7: les contrasenyes de la còpia de seguretat es van xifrar sense ell.
