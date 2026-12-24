---
layout: default
title: "Vanuit de broncode"
parent: "Upgraden"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# Vanuit de broncode
{: .no_toc }

Upgrade een installatie die vanuit de broncode is gebouwd
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Een installatie die vanuit de broncode is gebouwd, upgrade je door de nieuwe release uit te checken, opnieuw te bouwen en de applicatie te herstarten. Je instellingen, formulieren, playbooks, certificaten en logs staan in `server/persistent`, dat Git en de build niet wijzigen.

---

## Voordat je upgradet

Bereid de upgrade zo voor dat je terug kunt als er iets misgaat:

* **Maak een back-up** onder **Instellingen → Back-ups**. De nieuwe release upgradet het databaseschema bij de eerste start.
* **Lees de [changelog](../changelog)** voor de releases tussen je versie en de nieuwe.
* **Ga je naar een nieuwe hoofdversie?** Volg eerst [Upgraden naar v7](../upgrade-7.html).
* **Controleer met welke Node.js-versie** de nieuwe release wordt gebouwd: `git show <version>:.nvmrc` toont die, na de `git fetch` van stap 1.
* **Installeer de MariaDB-client** (`mariadb-client`, of `mariadb` op RHEL) als die ontbreekt: de back-ups hebben hem nodig, en AnsibleForms upgradet de database pas als het er een heeft gemaakt.
* **Kom je van 6.5?** De playbooks draaien op een eigen runner: zie ook [Van 6.5 naar 7](#from-65-to-7).

---

## Van 6.5 naar 7

6.5 draaide de playbooks binnen de app; 7 draait ze op een runner, een tweede proces. Eén keer, boven op de stappen hieronder:

1. Installeer, voordat je 6.5 stopt, de MariaDB-client en `sshpass`, maak de back-up, en bewaar een kopie van de hele map `persistent`. In de back-up ontbreken de playbooks, de certificaten en `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Ga over naar de Node.js-versie van de nieuwe release, stop de app met `pm2 stop ansibleforms`, en doe stap 1 en 2 hieronder
3. Voeg vóór de eerste start `RTE_TOKEN` en `CONFIG_SEED_PATH` toe aan `persistent/.env`, en maak de config seed `persistent/seed.yaml`, beide zoals de [installatie](../installation/from-source.html#run) laat zien
4. Start, in plaats van stap 3 hieronder, de app en daarna voor het eerst de runner:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Een admin die nog het standaardwachtwoord heeft, kiest bij de volgende aanmelding een nieuw. `ADMIN_PASSWORD` wijzigt een admin die al bestaat niet.

---

## 1. Haal de nieuwe release op

Haal de release-tags op en check de gewenste release uit. Release-tags dragen het versienummer, en `git tag` toont ze; de branch `main` kan wijzigingen bevatten die nog niet zijn uitgebracht:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Opnieuw bouwen

Bouw opnieuw in dezelfde drie stappen als bij de installatie. Bouw eerst de client opnieuw:

```bash
cd client
npm ci
npm run build
```

Werk daarna de afhankelijkheden van de server bij:

```bash
cd ../server
npm ci --omit=dev
```

Kopieer tot slot de opnieuw gebouwde client weer naar de map `views` van de server:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Vergelijk `.env.example`, in de root van de repository, met je `persistent/.env` om instellingen over te nemen die de release toevoegt.

---

## 3. Herstarten

Herstart de applicatie en haar runner, de [Node-runner](../rte/run.html) (dezelfde server met `AF_ROLE=rte`), om de nieuwe code te laden. Het databaseschema wordt bij de eerste start geüpgraded:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Kom je van 7.2, dan draaide de runner in databasemodus, met de database-instellingen en `RTE_URL`, verouderd in 7.3.0 en verwijderd in 8.0.0. Start hem opnieuw in inbound-modus, en declareer hem met een AnsibleForms-referentie in de seed of onder **Verbindingen → Runners**, zoals de [installatie](../installation/from-source.html#run) laat zien: `pm2 delete ansibleforms-rte`, en daarna het bijbehorende `pm2 start`-commando.

Draai je de applicatie zonder PM2, stop dan `npm run start` en het proces van de runner, en start ze opnieuw.

---

## 4. Controleer de upgrade

Volg het log van de applicatie terwijl die start:

```bash
pm2 logs ansibleforms
```

De versie alleen zegt niet dat de database is geüpgraded. Dit antwoordt `{"status":"ready"}` zodra dat zo is, met het adres en de poort van je installatie:

```bash
curl -k https://localhost:8443/api/v2/ready
```

In AnsibleForms toont **Help → Over** de versie die draait, en **Observability → Overzicht → Status** de gezondheid van de database, het schema en de andere systemen waarvan AnsibleForms afhankelijk is.

---

## Terugdraaien

Teruggaan naar **7.11.0 of nieuwer** vraagt alleen de oude code: check de versie uit die je eerder draaide, die **Help → Over** toonde, met `git checkout <version>`, en bouw en herstart daarna zoals in stap 2 en 3.

Een **oudere release** heeft ook de back-up nodig die vóór de upgrade is gemaakt (zie [Terug naar een oudere release](index.html#going-back-to-an-older-release)):

1. Stop beide processen met `pm2 stop ansibleforms ansibleforms-rte`, check de oude versie uit en bouw die opnieuw zoals in stap 2
2. Maak de database leeg en laad de back-up, met `<folder>` als de map van de back-up en met de databasegebruiker van `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Wordt een MySQL-server met een eigen certificaat geweigerd met `self-signed certificate in certificate chain`, voeg dan `--ssl-verify-server-cert=OFF` toe
3. Zet de configuratie en formulieren ervan terug, en verwijder de map `roles` die 7.11.0 heeft toegevoegd (onder 7.9.0 ook `categories` en `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Start beide processen weer met `pm2 restart ansibleforms ansibleforms-rte`

**Terug naar 6.5**, dat geen runner heeft en de config seed van 7 weigert, verwijder je ook de runner voordat je de app start: `pm2 delete ansibleforms-rte`, en daarna `pm2 save`. Haal `RTE_TOKEN` en `CONFIG_SEED_PATH` uit `persistent/.env`, en ook `ENCRYPTION_SECRET` als je het met 7 hebt toegevoegd: de wachtwoorden van de back-up zijn zonder versleuteld.
