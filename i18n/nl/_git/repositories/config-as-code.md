---
layout: default
title: "Configuratie in git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configuratie in git
{: .no_toc }

Elke instelling bewaard in een git-repository, in beide richtingen gelezen en geschreven
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders die de instellingen, de gebruikers en de verbindingen van AnsibleForms in git willen laten reviewen en versioneren, sinds 7.8.0.

---

## De gebruikstypen

De stap **Gebruik** van een repository, in de wizard en op het tabblad **Gebruik** van haar pagina, zegt wat de app eruit haalt. De typen zijn gegroepeerd onder zes kopjes, elk met het aantal typen dat het bevat, bijvoorbeeld **Ontwerper (8)**. Elk type heeft een eigen selectievakje en een korte regel die zegt wat de repository ervoor bevat; het vakje van een kopje vinkt elk type van dat kopje aan of uit dat aangevinkt kan worden.

| Kopje | Gebruikstypen (vlag) |
|---|---|
| **Ontwerper** | **Categorieën** (`use_for_categories`), **Constanten** (`use_for_constants`), **Formulieren** (`use_for_forms`), **Inventarissen** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Uitvoeringsomgevingen** (`use_for_rte`, vanaf 7.9.0), **Referentietypes** (`use_for_credential_types`, vanaf 7.15.0) |
| **Jobs** | **Planners** (`use_for_schedules`) |
| **Systeem** | **Algemeen** (`use_for_general`, waar ook de instellingen van de pagina's **Jobs** en **Beveiliging** bij horen) en, tot en met 7.13 onder **Verbindingen**, **SSH** (`use_for_ssh`), **Chat-assistent** (`use_for_chat_assistant`) en **MCP** (`use_for_mcp`) |
| **Uiterlijk** | **Standaardwaarden** (`use_for_defaults`), **Logo** (`use_for_logo`), **Pictogram** (`use_for_icon`), **Naam** (`use_for_name`), **Links** (`use_for_links`), **Labels** (`use_for_labels`), **Aankondigingen** (`use_for_announcements`) |
| **Toegang** | **Disclaimer** (`use_for_disclaimer`), **Gebruikers** (`use_for_users`), **Groepen** (`use_for_groups`), **Rollen** (`use_for_roles`), **Delegaties** (`use_for_delegations`, vanaf 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Verbindingen** | **Repositories** (`use_for_repositories`), **Inloggegevens** (`use_for_credentials`), **Secret stores** (`use_for_secret_stores`), **Registries** (`use_for_registries`, vanaf 7.9.0), **Databases** (`use_for_databases`), **Runners** (`use_for_runners`), **Meldingen** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Tracing** (`use_for_tracing`, vanaf 7.13.0) |

**Formulieren**, **Referentietypes**, **Inventarissen**, **Playbooks**, **Workflows** en **Uitvoeringsomgevingen** mogen op meerdere repositories aangevinkt zijn. Een formulier voert de playbooks van de eerste **Playbooks**-repository uit, tenzij het met `playbookRepository` zijn eigen noemt. Elk ander type hoort bij hoogstens één repository, en een tweede wordt geweigerd door de API en door de config seed. Een type dat een andere repository heeft, staat grijs aangevinkt en uitgeschakeld, met een tooltip die die repository noemt: `Already managed by the "platform" repository`.

Een gebruikstype aan- of uitzetten is alleen een wijziging voor beheerders, net als de **Uri** en de **Branch** (zie [Wie een repository mag wijzigen](adding.html#who-may-change-a-repository)).

---

## Waar een repository ze bewaart

Een repository bewaart een type in elk YAML-bestand, met elke naam en in elke map: de sleutel op het hoogste niveau zegt welk type het bevat. Die sleutel is `controller_` plus de sleutel van het type: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Alleen de uitvoeringsomgevingen hebben een andere, `runner_execution_environments:`. Elk `.yaml`- of `.yml`-bestand van de repository wordt bekeken, op elke diepte, verborgen bestanden en mappen uitgezonderd. Een bestand kan meerdere typen bevatten, en een type kan over veel bestanden verspreid zijn.

| Sleutel | Bevat |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | één map, voor wat de app maar één keer heeft; hoogstens één bestand geeft hem |
| `controller_users:` | een lijst van gebruikers, elk herkend aan zijn `type` (lokaal als het ontbreekt) en zijn `username` |
| `controller_disclaimer:` | een lijst van versies, elk herkend aan zijn `version` |
| `controller_approval_delegations:` | een lijst van delegaties, elk herkend aan zijn `user` en zijn `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | de rollen en de categorieën als lijsten, de constanten als één map: zie [Rollen](roles.html), [Categorieën](categories.html), [Constanten](constants.html) |
| `runner_execution_environments:` | een lijst van [uitvoeringsomgevingen](../rte/designer.html), elk herkend aan haar `name`, uniek over de repositories heen (`runner_rte:` vóór 7.10.0, nog steeds gelezen) |
| `controller_credential_types:` | een lijst van [eigen referentietypes](../credentials/custom-types.html), elk gevonden op zijn `name`, uniek over de repositories; vanaf 7.15.0 |
| elke andere `controller_`-sleutel | een lijst van items, elk herkend aan zijn `name` |

Een object wordt herkend aan zijn naam binnen zijn type, nooit aan zijn bestand: een item dat naar een ander bestand verhuist, houdt zijn object. Een gewone sleutel (`credentials:`, de `roles:` van een Galaxy-requirementsbestand, de `labels:` van een variabelenbestand) hoort bij geen enkel type, en de app leest of schrijft hem nooit. Een formulier is nooit het bestand van een type, en een sleutel van een type waarvoor de repository niet wordt gebruikt, blijft ongemoeid, met een hint in de pull-uitvoer.

### Rollen, categorieën en constanten

Elk van de drie is een eigen gebruikstype, dat hoogstens één repository bevat, en heeft een eigen pagina: [Rollen](roles.html), [Categorieën](categories.html) en [Constanten](constants.html).

Elk wordt gelezen uit de bestanden van zijn repository die zijn sleutel op het hoogste niveau geven, met elke naam en in elke map; één bestand kan alle drie geven. Elk mag over meerdere bestanden zijn verspreid, waarbij elke rol, categorie of constante één keer wordt gegeven: de Designer toont de bestanden van de categorieën en de constanten naast hun editors, waar je een map of een bestand toevoegt en er een verwijdert. Een sleutel die geen repository bevat, blijft lokaal, in bestanden van zijn lokale map: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) of [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Wat `config.yaml` nog bevat, verouderd sinds 7.11.0, verhuist daarheen bij het starten.

{: .note }
> Het gecombineerde bestand van vroeger van een repository, met gewone sleutels `roles:`, `categories:` en `constants:`, wordt in 7.x nog gelezen voor een sleutel die geen bestand geeft: verouderd sinds 7.8.0 en vanaf 8.0 niet meer gelezen, zoals de serverlog, de pull-uitvoer en de pagina van de repository melden. Verplaats elke sleutel naar een eigen bestand, bijvoorbeeld `roles.yaml` met `controller_roles:`. Vanaf 7.9.0 geeft de basisconfiguratie bij de start haar categorieën en constanten aan hun lokale mappen, en houdt ze de rollen die geen repository bevat.

De vroegere schakelaar **Gebruiken voor configuratie** bestaat niet meer: een bijgewerkte instantie geeft **Rollen**, **Categorieën** en **Constanten** aan de repository die hem had. De config seed, de items `controller_repositories:` van een repository en de API aanvaarden `use_for_config` nog als verouderde alias van de drie, met een waarschuwing.

---

## In beide richtingen: git en de app

Een repository die voor een type wordt gebruikt, blijft in beide richtingen gelijk met de app, en wat draait blijft de database van de app.

| Richting | Wat er gebeurt |
|---|---|
| Van git naar de app | Na elke pull, clone of reset van de repository, en bij het starten van de server, worden de bestanden ingelezen: een nieuwe naam maakt een object, een gewijzigd item wijzigt het, een verwijderd item verwijdert het. Na een reset wordt een object zonder item in plaats daarvan in de app gehouden, losgekoppeld van de repository |
| Van de app naar git | Opslaan in de app schrijft terug in het bestand van het item: alleen de gewijzigde velden, met behoud van de commentaren, andere sleutels en andere items van het bestand. Een nieuw object komt aan het einde van het eerste bestand met de sleutel van het type, anders in een nieuw bestand in de root met de naam van het type (`credentials.yaml`, `delegations.yaml`); verwijderen haalt zijn item weg. Het wacht op de **Push** van de repository |

Wat een item weglaat, of bewust verwijdert, volgt twee regels, de rollen, categorieën en uitvoeringsomgevingen daargelaten:

- **Een sleutel die is verwijderd** uit een item van een lijst krijgt weer de waarde die een nieuw object krijgt; alleen een geheim blijft bewaard. Bij een type dat één map is, zoals `controller_defaults:`, blijft wat het bestand weglaat zoals de app het heeft.
- **`state: absent`** in een item van een lijst verwijdert het object ervan, net als het verwijderen van het item, ook na een reset. De config seed accepteert het niet.

Sommige items worden niet toegepast zoals ze zijn, en de pull-uitvoer meldt dat:

| Item | Wat er gebeurt |
|---|---|
| Ongeldig | Wordt apart geweigerd, met zijn plaats en de reden; het object met zijn naam blijft zoals het was, en de andere items worden toegepast |
| Twee met dezelfde naam | Worden allebei geweigerd, met vermelding van beide plaatsen |
| Noemt een object dat er nog niet is, zoals een runner zijn referentie | Wacht, en wordt opnieuw gelezen wanneer dat type weer wordt gepulld |
| Verwijderd, terwijl iets zijn object nog gebruikt | Geweigerd: het object blijft bewaard totdat niets het nog gebruikt |
| Hernoemd in git | Wordt gevolgd als één naam uit een bestand verdwijnt en er één nieuwe naam in verschijnt, met de rest ongewijzigd: het object houdt zijn geheimen en wat het gebruikt |
| Ook gedeclareerd door de [config seed](../seed/) | Wordt niet toegepast: het object van de seed, of het veld van de pagina dat de seed declareert, blijft van de seed |

### Een gebruik in- of uitschakelen

Een repository opslaan met een type in- of uitgeschakeld vraagt eerst wat er moet gebeuren, en toont wat de wijziging zal doen.

| Wijziging | Vraag | Wat het doet |
|---|---|---|
| Aan | **Inloggegevens inschakelen**: `platform gebruiken voor Inloggegevens?` | De repository wordt gepulld en haar items ingelezen; bij een naam die beide hebben wint git; de andere objecten van de app worden naar de repository geschreven, zonder hun geheimen, wachtend op **Push** |
| Uit | **Inloggegevens uitschakelen**: `platform niet meer gebruiken voor Inloggegevens?` | De repository wordt nog één keer gepulld, daarna worden haar objecten losgekoppeld: ze blijven ongewijzigd in de app, en de bestanden in git blijven zoals ze zijn |
| Meerdere | **Gebruik wijzigen**: `Wijzigen waarvoor platform gebruikt wordt?` | Eén vraag, een sectie per type, bevestigd met **Gebruik opslaan** |

De vraag noemt ook wat in de app blijft: de objecten van de config seed, runners die zichzelf in databasemodus [registreerden](../runners/list.html#registration-in-database-mode), en die welke op goedkeuring wachten. Een melding zegt daarna wat elk type overnam, bijvoorbeeld `Inloggegevens: 2 uit de bestanden gelezen, 3 naar de repository geschreven (wachtend op Push), 1 vervangen door git, 0 behouden in deze app.`

### Wat de pull-uitvoer zegt

**Uitvoer van laatste pull tonen** van de repository bevat na de eigen uitvoer van git een regel per type.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Een object dat in een repository bewaard wordt, toont **Repository: platform** op zijn pagina (de naam van zijn repository), met het bestand van zijn item in de tooltip. Opslaan schrijft dat bestand, en de **Push** van de repository stuurt het naar git.

---

## Geheimen

Git bevat nooit een geheim in klare tekst: een geheim veld van een item is alleen een `${ENV}`-verwijzing, opgelost uit de omgeving. Wachtwoorden, tokens, client secrets en sleutels worden geschreven als `${SEED_RTE_TOKEN}`, zoals in de [config seed](../seed/). Een item met een geheim in klare tekst, of dat een variabele noemt die niet is ingesteld, wordt geweigerd en genoemd in de pull-uitvoer; dat geldt ook voor een variabele van de server zelf (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Ontbreekt een geheim in een item, dan blijft dat uit de database van de app behouden, en de app schrijft haar eigen objecten naar git zonder hun geheimen.

Een geheim dat in de app wordt ingetypt voor een object waarvan het item het als `${ENV}`-verwijzing geeft, wordt geweigerd: wijzig de variabele, of het item in git. Hoe je de variabelen op elk platform instelt, staat in [Geheimen uit de omgeving](../secrets-from-the-environment.html).

---

## De designer en deze bestanden

De designer blijft weg van de bestanden die bij de gebruikstypen horen, zodat een formulierwijziging nooit een instelling verandert. Hij toont, leest, schrijft of verwijdert nooit een bestand dat de sleutel geeft van een type dat zijn repository bevat, noch de afbeeldingen die zo'n bestand noemt. Hij weigert ook een bestand te schrijven waarvan de inhoud de sleutel van een type zou geven, en het laden van formulieren leest zo'n bestand nooit als formulier.

---

## Elk type, met een voorbeeld

De items van elk type hebben het formaat van de config seed, zodat een seed-item en een repository-item uitwisselbaar zijn. [Elk type, met een voorbeeld](config-types.html) toont de YAML van elk:

- [Categorieën, constanten en rollen](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Uitvoeringsomgevingen](config-types.html#execution-environments){: #execution-environments}
- [Planningen](config-types.html#schedules){: #schedules}
- [Algemeen](config-types.html#general){: #general}
- [Standaardwaarden, logo, pictogram, naam en links](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Labels en aankondigingen](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Disclaimer](config-types.html#disclaimer){: #disclaimer}
- [Gebruikers en groepen](config-types.html#users-and-groups){: #users-and-groups}
- [Goedkeuringsdelegaties](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP en SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositories](config-types.html#repositories){: #repositories}
- [Referenties, secret stores en databases](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registries](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Uitgeschakeld](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Meldingen en syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Chat-assistent en MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
