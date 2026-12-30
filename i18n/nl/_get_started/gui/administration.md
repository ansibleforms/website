---
layout: default
title: "Beheer"
parent: "Rondleiding door de interface"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 120b2a044c778930b1824d35300274ebde044579
---

# Beheer
{: .no_toc }

Het menu Instellingen: het systeem, het uiterlijk, toegang en verbindingen, en de observability-pagina's
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Het menu Instellingen

**Instellingen** in de kopbalk opent de beheerpagina's, in het linkermenu gegroepeerd onder **Systeem**, **Uiterlijk**, **Toegang** en **Verbindingen**. Elk item verschijnt alleen voor een gebruiker met de rolinstelling die de pagina nodig heeft: `allowBackupOps` voor **Back-ups**, en `showSettings` voor elke andere pagina. Vanaf 7.3.0 openen drie opties een deel ervan zonder de rest:

| Rolinstelling | Opent |
|---|---|
| `showAppearanceSettings` | De pagina's onder **Uiterlijk** |
| `showAccessSettings` | De pagina's onder **Toegang**, behalve **LDAP**, **SSO** en **Referenties**, vanaf 7.13.0; alleen wat niet meer rechten heeft dan de gebruiker zelf kan worden gewijzigd |
| `showConnectionsSettings` | De pagina's onder **Verbindingen**, behalve **Syslog** en **Tracing**, en **Referenties** (vanaf 7.15.0 onder **Toegang**), **SSH**, **Chat-assistent** en **MCP** (vanaf 7.14.0 onder **Systeem**); repositories, secret stores en beschermde referenties blijven door een beheerder te wijzigen |

Zie [Rollen](../repositories/role-options.html) voor de rolinstellingen.

---

## Lijsten en recordpagina's

Vanaf 7.3.0 delen de lijsten en recordpagina's van de instellingen één indeling, met hun bedieningselementen op een eigen rij onder de titel:

| Deel | Hoe het werkt |
|---|---|
| Zoekvak | Als eerste in die rij op elke instellingenpagina en recordpagina. Een woord beperkt alle tabbladen tegelijk: de overeenkomende velden, rijen of regels verschijnen onder de naam van hun tabblad |
| Paginagrootte | Een tabel toont zoveel rijen als op het scherm passen, tot er een paginagrootte wordt gekozen: 10, 20, 50 of 100 |
| Kolommen | Elke kolom met een naam is sorteerbaar, en een lege cel toont `–`. Vanaf 7.1.0 sleep je de lijn rechts van de kop van een kolom om haar breedte te wijzigen; een dubbelklik geeft haar eigen breedte terug |
| Knop **Kolommen** | Toont of verbergt kolommen. **Sla preset op** bewaart de keuze onder een naam, in deze browser |
| **Exporteer CSV** | Slaat de aangevinkte rijen op, of elke rij die de zoekopdracht overlaat als er geen is aangevinkt, met al hun kolommen |
| Selectievakjes | Rijen hebben ze alleen waar er iets te doen valt met de aangevinkte rijen, en het rijmenu (⋮) biedt dezelfde actie |
| Rijmenu | Korte labels, zoals **Bewerken** en **Verwijderen**. Een lijst met een kolom **Ingeschakeld** heeft die als eerste, en biedt in elk rijmenu **Inschakelen** of **Uitschakelen**, al naar gelang wat van toepassing is |

De lijsten met een kolom **Ingeschakeld** zijn de SSO-providers, de LDAP-directory's, de runners, de planningen, de meldingskanalen, de syslogservers, de aankondigingen, de labels en de versies van de disclaimer, en vanaf 7.9.0 de repositories, de registries, de referenties, de secret stores, de databases en de builders, en vanaf 7.13.0 de trace-collectors.

---

## Systeem

De instantie zelf: de instellingen, de back-ups en, vanaf 7.14.0, de SSH-sleutel, de chatassistent en de MCP-server.

| Pagina | Waarvoor het dient |
|---|---|
| **Algemeen** | De omgevingsvariabelen van de server, in tabbladen, vanaf 7.14.0 **Server**, **Database**, **Mappen**, **Bewaartermijn**, **Back-ups**, **Git**, **YTT** en **Logboek**. Weggelaten zijn die welke een andere pagina wijzigt (**Jobs**, **Beveiliging**, **MCP**, **Chat-assistent**, de [systeemtaken](../jobs/system-tasks.html)) en die welke alleen de omgeving instelt, zoals `OTEL_*`. Zie [Omgevingsvariabelen](../customization/). |
| **Jobs** | Vanaf 7.14.0, hoe de jobs draaien en wat een start mag doen, in tabbladen: **Starten**, **Uitvoer**, **Limieten**, **Uploads** en **AWX / Ascender**. Tot en met 7.13 stonden deze instellingen onder **Algemeen**. Zie [Functies](../customization/features.html). |
| **Back-ups** | Back-ups maken, herstellen en verwijderen van de database en de lokale mappen van de designer. Zie [Back-ups](../production/backups.html). |
| **SSH** | Het sleutelpaar waarmee de app verbinding maakt met git, en de known hosts. Tot en met 7.13 onder **Verbindingen**. Zie [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Beveiliging** | Vanaf 7.14.0 de regels die de instantie veilig houden, in tabbladen: **Aanmelden**, **Tokens**, **HTTPS**, **Headers** en **Expressies**. Tot en met 7.13 stonden deze instellingen onder **Algemeen**. Zie [Beveiligingsvariabelen](../customization/security.html). |
| **Chat-assistent** | De AI-provider van de chatassistent. Tot en met 7.13 onder **Verbindingen**. Zie [Chat-assistent](../chat/). |
| **MCP** | De MCP-server voor AI-agents. Tot en met 7.13 onder **Verbindingen**. Zie [MCP](../mcp/). |

![Instellingen > Algemeen](../assets/screenshots/settings.jpg)

### Back-ups

De lijst met back-ups, nachtelijk en handmatig: **Back-up maken** maakt er nu een, en het menu van een rij heeft **Openen**, **Downloaden**, **Herstellen** en **Verwijderen**. Vanaf 7.11.0 haalt **Back-up importeren** een gedownloade back-up binnen, van deze host of een andere.

![Instellingen > Back-ups](../assets/screenshots/backups.jpg)

### Herstellen

**Herstellen** toont wat de back-up bevat en herstelt die daarna; **Maak eerst een nieuwe back-up aan voor het herstellen (aanbevolen)** is standaard aangevinkt.

![Een back-up herstellen](../assets/screenshots/restore.jpg)

---

## Uiterlijk

Hoe de instantie er voor iedereen uitziet, en de berichten die ze toont.

| Pagina | Waarvoor het dient |
|---|---|
| **Standaardwaarden** | Het thema, de taal, de formulierweergave, de tijdzone, het datumformaat en de menubreedte van gebruikers die niets hebben gekozen. Zie [Standaardwaarden](../appearance.html#defaults). |
| **Huisstijl** | Vanaf 7.12.0 één pagina met drie tabbladen: de [naam](../appearance.html#name) van de applicatie, het [logo](../appearance.html#logo) in de kopbalk en het [pictogram](../appearance.html#icon) in het browsertabblad. |
| **Links** | De link naar de Designer en, vanaf 7.14.0, die naar Observability, en je eigen links en menu's in de kopbalk. Zie [Links](../appearance.html#links). |
| **Labels** | Labels naast het logo, zoals PRODUCTION en EU. Zie [Labels](../appearance.html#labels). |
| **Aankondigingen** | Berichten onder de kopbalk, elk van zijn begin tot zijn einde. Zie [Aankondigingen](../announcements.html). |

---

## Toegang

Wie zich mag aanmelden, en wat hij daarna mag doen.

| Pagina | Waarvoor het dient |
|---|---|
| **Disclaimer** | Voorwaarden die elke gebruiker één keer accepteert, en wie welke versie heeft geaccepteerd. Zie [Disclaimer](../disclaimer.html). |
| **Referenties** | De accounts en geheimen die formulieren, playbooks en verbindingen gebruiken. Tot en met 7.14 onder **Verbindingen**. Zie [Referenties](../credentials.html). |
| **Gebruikers** | De lokale gebruikers, en die van LDAP en single sign-on. Zie [Gebruikers en groepen](../users-and-groups.html). |
| **Groepen** | De lokale groepen, en die van LDAP en single sign-on. Zie [Gebruikers en groepen](../users-and-groups/local-group.html). |
| **Rollen** | De rollen: wie ze heeft en wat ze toestaan. Zie [Rollen](../repositories/roles.html). |
| **Delegaties** | Wie voor wie goedkeurt tijdens afwezigheid, vanaf 7.12.0. Zie [Delegaties beheren](../profile/approvals/managing.html). |
| **LDAP** | Aanmelden met een LDAP-directory of Active Directory. Zie [LDAP](../authentication/ldap.html). |
| **SSO** | Single sign-on met Entra ID of OpenID Connect-providers. Zie [Authenticatie](../authentication/). |

![Toegang > LDAP, de hoofddirectory](../assets/screenshots/ldap.jpg)

![Toegang > Referenties, het tabblad Aanmelding van een referentie](../assets/screenshots/credentials.jpg)

---

## Verbindingen

De systemen die AnsibleForms bereikt, en waarmee het zich daarbij aanmeldt.

| Pagina | Waarvoor het dient |
|---|---|
| **Repositories** | De git-repositories waar de formulieren en playbooks vandaan komen. Zie [Git-repositories](../repositories/). |
| **Registries** | De containerregistries waarheen de uitvoeringsomgevingen worden gepusht, vanaf 7.9.0. Zie [Registries](../registries.html). |
| **Secret stores** | HashiCorp Vault en CyberArk, waaruit referenties kunnen worden gelezen. Zie [Secret stores](../secret-stores/). |
| **Databases** | De databases die formulieren bevragen, elk met zijn referentie. Zie [Databases](../databases.html). |
| **Runners** | Waar jobs draaien: AnsibleForms-runners voor playbooks, en AWX en dergelijke voor templates. Zie [runners](../runners.html). |
| **Builders** | De builders die de images van de uitvoeringsomgevingen bouwen, vanaf 7.9.0. Zie [AnsibleForms-builder](../rte/builder.html). Het tabblad **Instellingen** van elke builder stelt zijn **Max. gelijktijdige builds** in. |
| **Meldingen** | SMTP-servers, Slack, Microsoft Teams, Telegram en webhooks. Zie [Meldingskanalen](../notification-channels.html). |
| **Syslog** | Syslogservers die het serverlog, het auditlogboek of beide ontvangen. Zie [Syslog](../production/logs.html#syslog). |
| **Tracing** | De collectors waar de OpenTelemetry-trace van elke job heen gaat, vanaf 7.13.0. Zie [Tracing](../production/tracing.html). |

---

## Observability

Hoe het met de instantie gaat en wat er is gebeurd, vanaf 7.13.0 onder **Observability** in de kopbalk. De pagina's hieronder zijn die van 7.14.0; zie [De observability-pagina's](../observability/).

| Pagina | Wat ze toont |
|---|---|
| [**Samenvatting**](../observability/summary.html) | Wat aandacht nodig heeft, de jobs van een periode en het systeem in één oogopslag |
| [**Jobs**](../observability/jobs.html) | De jobs die nu gepland zijn, lopen en wachten, en die welke in een periode eindigden |
| [**Topologie**](../observability/topology.html) | De controllernodes, de runners en de builders, en hoe elk verbonden is |
| [**Status**](../observability/status.html) | De gezondheid van de instantie en de systemen waarvan ze afhankelijk is |
| [**Inzichten**](../observability/insights.html) | **Formulierruns**, **Hostwijzigingen**, **Hostfouten** en **Goedkeuringen**: wat de laatste dagen opleverden |
| [**Resources**](../observability/resources.html) | **Rekenkracht**, **Geheugen**, **Netwerk** en **Opslag**: wat de server gebruikt |
| [**Verbindingen**](../observability/connections.html) | **Repositories**, **Runners**, **Builders** en **Meldingen**: of ze werken en het bijhouden |
| [**Auditlogboek**](../observability/audit-log.html) | Wie wat heeft gewijzigd, en of dat was toegestaan |
| [**Serverlog**](../production/logs.html) | Het eigen log van de server, voor het oplossen van problemen |

### Serverlog

De regels van het log voor de periode die naast de titel is gekozen, vandaag bij het openen, de nieuwste eerst en live gevolgd terwijl ze worden geschreven. Kaarten en een grafiek tellen de fouten en de waarschuwingen, en een klik op een dag van de grafiek toont alleen die dag. Het zoekvak vindt een tekst in de regels, en **Exporteer CSV** slaat de gevonden regels op. Zie [De pagina Serverlog](../production/logs.html#the-server-log-page).

![Observability > Serverlog](../assets/screenshots/logs.jpg)

---

## API-documentatie

**API-documentatie** in het helpmenu (het vraagteken in de kopbalk) linkt naar de Swagger UI van de REST API op `/api/v2/docs`. Zie [API](../api/).

![Swagger-interface](../assets/screenshots/swagger.jpg)
