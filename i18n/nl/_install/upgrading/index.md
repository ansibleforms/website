---
layout: default
title: "Upgraden"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Upgraden
{: .no_toc }

Breng AnsibleForms naar een nieuwere release
{: .fs-6 .fw-300 }

---

Voor beheerders van een draaiende instantie: ga naar een nieuwere release, met de methode waarmee je hebt geïnstalleerd.

---

## In deze sectie

De upgradeprocedure hangt af van hoe je AnsibleForms hebt geïnstalleerd. Elke methode wordt op een eigen pagina beschreven:

| Pagina | Wat er aan bod komt |
|---|---|
| [Upgraden naar v7](../upgrade-7.html) | Wat je nog op 6.5 moet aanpassen, voordat je naar 7 gaat |
| [Met het installatieprogramma](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, voor een installatie die het installatieprogramma heeft gemaakt of kan overnemen: back-up, release notes en rollback |
| [Docker](docker.html) | Haal het nieuwe image op en maak de container opnieuw aan met dezelfde instellingen |
| [Docker Compose](docker-compose.html) | Haal het nieuwe image op en herstart het docker-compose-project |
| [Vanuit de broncode](from-source.html) | Haal de nieuwe code op, bouw hem opnieuw en herstart de applicatie |
| [Kubernetes](kubernetes.html) | Ververs de chartrepository en voer `helm upgrade` uit met je waarden |

{: .note }
> **Eerst een back-up** Maak een back-up voordat je upgradet (**Instellingen → Back-ups**). Het databaseschema wordt bij de eerste start van de nieuwe release geüpgraded, dus de back-up is je terugvalpunt als er iets misgaat. Vanaf 7.3.0 maakt de worker er ook zelf een voordat hij vanaf een oudere release upgradet, met de naam van de release, tenzij [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) `0` is.

Welke release je krijgt, hangt af van de image-tag die je draait: `latest` volgt de nieuwste hoofdversie, terwijl een tag als `7` op die hoofdversie blijft. Alle tags staan onder [Image-tags](../installation/#image-tags).

---

## Van 7.13 naar 7.14

7.14.0 groepeert de instellingen naar hun doel, en een paar ervan zijn verdwenen of worden anders gelezen. Controleer deze punten na de upgrade, bij elke methode:

* **Verplaatste instellingen**: de instellingen van de jobs hebben een eigen pagina, **Instellingen > Systeem > Jobs**, en die van aanmelden, tokens, HTTPS, headers en expressies staan onder **Instellingen > Systeem > Beveiliging**. **SSH**, **Chat-assistent** en **MCP** gingen van **Verbindingen** naar **Systeem**. Hun waarden blijven zoals ze zijn
* **Het logniveau van de console**: de console volgt [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Als `LOG_CONSOLE_LEVEL` (`notice` als het niet is ingesteld) daarvan afweek, tonen `docker logs` en `kubectl logs` meer of minder regels dan voorheen
* **Het filter van de jobuitvoer**: de standaard is het woord `low`, niet meer de tekst `[low]`. Een waarde die je zelf hebt ingesteld, blijft (zie [Een job volgen](../jobs/following.html#follow-a-job))
* **Het zoeken in het serverlog**: het zoekt de tekst die je typt, niet meer een reguliere expressie

Vier variabelen worden niet meer gelezen. Verwijder ze uit de omgeving: een die nog is ingesteld, wordt bij de start in het log genoemd, en een in de `controller_general:` van een repository wordt overgeslagen en in de pull-uitvoer genoemd:

| Variabele | Wat nu geldt |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` is ook het niveau van de console |
| `JOBS_LIST_SIZE` | De jobslijst toont elke job, in pagina's |
| `LOG_VIEW_LINES` | Het serverlog toont elke regel, in pagina's |
| `RTE_FILES_MAX_MB` | De mappen die naar een runner worden gestuurd, hebben geen maximale grootte |

De oude adressen van de verplaatste pagina's worden niet gevonden, en verwijzen niet door. Wijzig de bladwijzers en links die ze gebruiken:

| Tot en met 7.13 | Vanaf 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, of `/settings/jobs` voor de validatie bij het starten, de te maskeren extravars en de velden van de gebruiker |
| `/settings/general/jobs` | `/settings/jobs`, of `/settings/general/folders` voor de mappen |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` en `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Terug naar een oudere release

Een oudere release start op een database die een nieuwere heeft geüpgraded, en kan er gezond uitzien, maar vindt niet meer alles wat de upgrade heeft verplaatst. Wat je herstelt, hangt af van de release waarnaar je teruggaat:

| Terug naar | Wat je herstelt | Waarom |
|---|---|---|
| 7.11.0 of nieuwer | Niets | Deze releases lezen dezelfde database en bestanden |
| 7.8.0 tot en met 7.10.x | De `config.yaml` van de back-up, of de hele back-up | De rollen zijn in 7.11.0 uit `config.yaml` naar een eigen map verplaatst, de categorieën en constanten in 7.9.0. Zonder die zijn er geen formulieren en draait er geen enkele job |
| 7.7.x of ouder | De hele back-up | 7.8.0 heeft ook gewijzigd hoe een eenmalige planning haar moment bewaart, en 7.6.0 heeft een kolom van de instellingen hernoemd |
| 6.5 | De hele back-up | De AWX-verbindingen, de mailinstellingen en de datasourcedefinities zijn verplaatst of verdwenen, en 6.5 toont zijn schemapagina in plaats van de formulieren |

Gebruik een back-up die **vóór** de upgrade is gemaakt: je eigen, of die welke AnsibleForms vanaf 7.3.0 zelf maakt voordat het de database upgradet, met als beschrijving *Before the upgrade to* en de nieuwe versie. Vanaf 7.15.0 verwijdert de bewaartermijn die laatste na verloop van tijd, dus download haar als je haar later nog nodig kunt hebben. Een back-up die op de nieuwe release is gemaakt, bevat een lege `config.yaml`. Alles wat na de back-up is opgeslagen, ook jobs, gaat verloren als je de hele back-up herstelt.

Drie dingen gelden voor elke methode:

* **Maak eerst de database leeg** en laad dan de back-up: de tabellen die alleen de nieuwere release heeft, zouden anders blijven staan en de volgende upgrade in de war brengen
* **Verwijder de map `roles`** zodra `config.yaml` terug is, als je onder 7.11.0 gaat, en onder 7.9.0 ook `categories` en `constants`, nooit bij 7.9 of 7.10, die ze gebruiken: de oudere release negeert wat je verwijdert, maar de volgende upgrade zou ze gebruiken in plaats van je `config.yaml`
* **Houd MySQL op 9.7** als de upgrade het daarheen heeft gebracht: MySQL 8.4 weigert te starten op de bestanden van 9.7, terwijl de oudere releases van AnsibleForms op 9.7 draaien

De stappen van elke methode staan onder **Terugdraaien** op de bijbehorende pagina: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Vanuit de broncode](from-source.html#roll-back) en [Kubernetes](kubernetes.html#roll-back). Het [installatieprogramma](../installation/installer.html#load-a-backup-by-hand) biedt zijn eigen rollback aan als de nieuwe versie niet reageert, die de database herstelt en, vanaf installatieprogramma 7.14.0, de `config.yaml` van een versie vóór 7.11.0. Een externe database op Kubernetes herstel je zelf.
