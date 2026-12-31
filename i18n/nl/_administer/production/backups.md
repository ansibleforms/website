---
layout: default
title: "Back-ups"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Back-ups
{: .no_toc }

Nachtelijke back-ups, wat ze bevatten, terugzetten, en wat je verder moet bewaren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvan je een back-up maakt

De nachtelijke back-up omvat de database en de lokale bestanden van de Designer. De rest kopieer je zelf:

| Wat | In de nachtelijke back-up | Wat te doen |
|---|---|---|
| De database | Ja | Niets |
| De lokale formulieren, rollen, categorieën, constanten, workflows, variabelenbestanden en inventarissen | Ja | Niets |
| Het omgevingsbestand van de instellingenpagina's, `.env` | Ja, zonder de hoofdgeheimen | De geheimen bewaren, zoals hieronder |
| `ENCRYPTION_SECRET` en `ACCESS_TOKEN_SECRET` | Nooit, bewust | Bewaar ze in je geheimenbeheerder: zonder het versleutelingsgeheim kunnen de referenties van een back-up niet worden gelezen |
| De back-ups zelf | Nee: ze staan op hetzelfde volume als de instantie | Kopieer [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) naar een andere host, of [download](#download-and-import) ze |
| De lokale playbooks, de uploads, de certificaten en de logs | Nee | Maak een back-up van de [persistente map](../how-it-works.html#in-the-persistent-folder), of bewaar de playbooks in een repository |
| De SSH-sleutel en de known hosts | Nee | Maak een back-up van de map `.ssh` van [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| De clones van de git-repositories | Nee: ze kunnen opnieuw worden gekloond | **Push** wat erop wacht, want een wijziging die niet is gepusht, staat alleen in de kloon |

Bij het Docker Compose-project bevat een kopie van de hele map `data/` alle bestanden, inclusief de SSH-sleutel, de eigen functies en de Ansible-rollen en -collections.

---

## Nachtelijke back-ups

AnsibleForms maakt elke nacht om middernacht een back-up van zichzelf, in de tijdzone van [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (standaard UTC). Sinds 7.8.0 is dit de systeemtaak **Database back-uppen**, waarvan een beheerder de tijd wijzigt onder **Jobs > Systeem** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); zie [Systeemtaken](../jobs/system-tasks.html). Deze instellingen sturen dat:

| Variabele | Standaard | Betekenis |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Waar back-ups worden geschreven, elk in een map met tijdstempel |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Hoeveel automatische back-ups worden bewaard, de nachtelijke en die van vóór een upgrade, `0` bewaart ze allemaal; de standaard was `7` tot en met 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | De opdracht die de database dumpt |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | De opdracht die bij het terugzetten een dump afspeelt |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Hoe lang de dump en het terugzetten mogen duren |

Gebruikers met de rolinstelling `allowBackupOps` kunnen ook op elk moment een back-up maken met **Back-up maken** op de pagina **Back-ups**. Alleen deze automatische back-ups worden door de bewaartermijn verwijderd, en alleen back-ups met een bruikbare dump tellen daarvoor mee, zodat een reeks mislukte nachten nooit de laatste goede verdringt.

Voordat een upgrade de database wijzigt, maakt de worker eerst een gewone back-up, één keer per release, met de naam *Before the upgrade to &lt;version&gt;*. Die verschijnt op de pagina **Back-ups**. Vanaf 7.15.0 telt en verwijdert de bewaartermijn haar samen met de nachtelijke; daarvoor werd ze nooit verwijderd. Als ze mislukt (geen dumptool, `BACKUP_PATH` niet schrijfbaar), stopt de upgrade en zegt waarom, zodat de app nooit start op een half bijgewerkte database. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` voert de upgrade uit zonder back-up.

De opdrachten mogen wrappers zijn zoals `docker exec <container> mysqldump`, als hun eerste woord lokaal bestaat. Vanaf 7.3.0 draaien ze zonder shell: aanhalingstekens en `$NAME` uit de omgeving van de opdracht werken, maar `;`, `|`, `&&`, `>` en `<` worden geweigerd.

---

## Databaserechten

De dump draait als [`DB_USER`](../customization/server.html#env_DB_USER), en heeft niet meer rechten nodig dan de applicatie zelf:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

De dump wordt gemaakt met `--no-tablespaces`, zodat het serverbrede recht `PROCESS` niet nodig is, en slaat de tabellen over die de draaiende processen beschrijven (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). Het terugzetten speelt hem af als dezelfde gebruiker. De pagina **Status** toont een waarschuwing bij de controle **Databasegebruiker** als de gebruiker rechten heeft op elke database, zoals `root`.

---

## Wat een back-up bevat

Elke back-up is een map onder `BACKUP_PATH`, genoemd naar de UTC-tijdstempel (`YYYYMMDDHHmmss`), met daarin:

| Bestand | Inhoud |
|------|---------|
| `ansibleforms.sql` | De dump van de database `AnsibleForms`: gebruikers, groepen, referenties, jobs, instellingen, het audittrail |
| `config.yaml` | Het bestand op [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), verouderd sinds 7.11.0, zolang het er is |
| `forms/` | De map op [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | De mappen op [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) en [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), vanaf 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | De mappen op [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) en [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), vanaf 7.11.0 |
| `staging/` | De map op [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), vanaf 7.11.0 |
| `managed.env` | Het omgevingsbestand dat de instellingenpagina's schrijven, zonder `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` en `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | De beschrijving van de back-up |

Elke map komt met zijn symbolische links, vermeld in `<folder>-links.json`; een map die niet is ingesteld of er niet is, wordt weggelaten. De back-uppagina toont één veld per map die erin zit.

De playbooks op [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) zitten **niet** in een back-up: ze zijn van de runner en kunnen groot zijn. Bewaar ze in een repository, of maak zelf een back-up van die map of het persistente volume.

Een back-up waarvan de dump mislukt, wordt weer verwijderd en als fout gelogd. De pagina **Status** waarschuwt als er geen back-up is of als de nieuwste meer dan twee dagen oud is, toont een probleem als de nieuwste geen bruikbare dump heeft, en controleert of het dumptool bestaat.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) bewaart in plaats daarvan de herstelpunten van de designer (standaard 60 dagen).

---

## Downloaden en importeren

Een back-up verlaat de host, en komt terug of gaat naar een andere host, als één `.tar.gz`-bestand vanaf de pagina **Back-ups**:

| Actie | Wat het doet |
|---|---|
| **Downloaden** | In het rijmenu van een back-up en op zijn pagina, vanaf 7.4.0. Slaat de back-upmap op als `ansibleforms-backup-<folder>.tar.gz`. |
| **Back-up importeren** | Boven de lijst, vanaf 7.11.0. Neemt een gedownload bestand en een optionele beschrijving, die de eigen beschrijving van het archief vervangt, en voegt het als nieuwe back-up toe aan de lijst. Er wordt nog niets teruggezet. |

Een import is hoogstens 10 GiB groot, en 20 GiB uitgepakt. Een archief dat geen back-up van AnsibleForms is, of dat geen databasedump heeft, wordt geweigerd. Beide acties worden in het [auditlogboek](../observability/audit-log.html) geschreven. Een gedownload bestand bevat de hele database en het omgevingsbestand met zijn andere inloggegevens, zoals `DB_PASSWORD`, dus bewaar het even veilig als de instantie zelf.

---

## Een back-up terugzetten

Zet terug vanaf de [pagina **Back-ups**](../gui/administration.html#restore), met **Maak eerst een nieuwe back-up aan voor het herstellen** aangevinkt. Bij het terugzetten:

* wordt `ansibleforms.sql` afgespeeld, wat de hele database vervangt; vanaf 7.3.0 wordt een back-up van een oudere release daarna opnieuw bijgewerkt, zoals bij de start van een nieuwe release, en wordt een patch die mislukt gemeld. Vanaf 7.14.0 worden de tabellen die de back-up niet bevat, toegevoegd door een nieuwere release, vóór die upgrade verwijderd, anders konden het token van een AWX-verbinding en de aanmelding van de mailserver verloren gaan
* kopieert `config.yaml` terug als de back-up er een heeft, en vervangt elke map die erin zit door de kopie uit de back-up: bestanden die niet in de back-up staan, worden verwijderd in plaats van bewaard, de links en de modus van de map blijven, en een mislukte kopie zet de map terug. Een map die niet in de back-up zit, zoals in een back-up van vóór 7.11.0 met alleen de formulieren, blijft zoals hij is
* wordt `managed.env` **niet** teruggezet, omdat die de host beschrijft waar de back-up vandaan kwam. De knop **Omgeving herstellen** zet hem op verzoek terug, bewaart het huidige bestand als `.env.bak`, en vereist een herstart.

Om terug te gaan naar een oudere release zet je de back-up terug terwijl **die** release draait, of met de hand, nooit met de nieuwere, die de database meteen weer upgradet: zie [Terug naar een oudere release](../upgrading/index.html#going-back-to-an-older-release).

Een back-up zonder bruikbare dump wordt geweigerd; vanaf 7.14.0 ook een waarvan de dump is afgekapt, voordat er iets wordt aangeraakt. Een terugzetting die halverwege mislukt, laat de database gedeeltelijk teruggezet achter: los de oorzaak op en voer de terugzetting opnieuw uit, voordat AnsibleForms herstart.

Jobs die draaiden toen de back-up werd gemaakt, komen terug als `abandoned`, omdat niets ze nog volgt.

Stel op een nieuwe host hetzelfde `ENCRYPTION_SECRET` in voordat je terugzet, anders kunnen de opgeslagen referenties niet worden ontsleuteld. Met een andere sleutel, zie [Het terugzetten](../security/secrets/backups-and-loss.html#restoring-it).
