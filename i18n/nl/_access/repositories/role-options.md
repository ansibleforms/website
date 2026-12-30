---
layout: default
title: "Rolinstellingen"
parent: "Rollen"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Rolinstellingen
{: .no_toc }

Wat een rol zijn leden laat doen, en hoe de instellingen van meerdere rollen samengaan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: elke instelling van een [rol](roles.html), wat ze toestaat en wie haar heeft als geen enkele rol iets anders zegt.

---

## De instellingen

De `options` van een rol schakelen functies in of uit voor de leden ervan. De pagina van de rol toont ze in vijf groepen, elke instelling met een (i) die zegt wat ze geeft, dezelfde tekst die de weergave **Rechten** van het profiel toont:

| Instelling | Laat de gebruiker toe om | Standaard |
|---|---|---|
| **Instellingen** | | |
| `showSettings` | Elke instellingenpagina te zien en te wijzigen; het serverlog en de back-ups hebben eigen instellingen | Alleen admins |
| `showAppearanceSettings` | De instellingen voor het uiterlijk te wijzigen, zonder de andere instellingen (vanaf 7.3.0) | Uit |
| `showAccessSettings` | Gebruikers, groepen, delegaties en de disclaimer te beheren, tot aan de eigen rechten, zonder de andere instellingen (vanaf 7.13.0) | Uit |
| `showConnectionsSettings` | De verbindingsinstellingen te beheren (referenties, runners en meer), en SSH, de chatassistent en MCP, zonder de andere instellingen (vanaf 7.3.0) | Uit |
| `allowBackupOps` | Back-ups van de database te maken en terug te zetten | Alleen admins |
| **Observability** | | |
| `showObservability` | Elke [observability-pagina](../observability/) behalve de twee logboeken te zien, zonder de instellingen (vanaf 7.13.0) | Alleen admins |
| `showLogs` | Het serverlog te zien | Alleen admins |
| `showAuditLog` | Het auditlogboek te zien, zonder de andere instellingen (vanaf 7.3.0) | Alleen admins |
| **Designer** | | |
| `showDesigner` | De designer te zien en te gebruiken | Alleen admins |
| `allowFormDesign` | De formulieren, de categorieën en de constanten in de designer te bewerken. Zonder deze instelling alleen-lezen (vanaf 7.3.0) | Aan |
| `designAllForms` | Elk formulier in de designer te zien en te bewerken. Zonder deze instelling alleen de formulieren van de rollen van de gebruiker (vanaf 7.5.0) | Aan |
| `allowPlaybookDesign` | De playbooks in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `designAllPlaybooks` | Elk playbook in de designer te zien en te bewerken. Zonder deze instelling alleen die de formulieren van de gebruiker gebruiken of die nog geen formulier gebruikt (vanaf 7.5.0) | Aan |
| `allowWorkflowDesign` | De workflows in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `designAllWorkflows` | Elke workflow in de designer te zien en te bewerken. Zonder deze instelling alleen die de formulieren van de gebruiker gebruiken of die nog geen formulier gebruikt (vanaf 7.5.0) | Aan |
| `allowInventoryDesign` | De inventarissen in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `allowVarsFileDesign` | De variabelenbestanden in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `allowRteDesign` | De [uitvoeringsomgevingen](../rte/designer.html) in de designer te bewerken. Zonder deze instelling alleen-lezen (vanaf 7.8.0) | Aan |
| `allowRteBuild` | De uitvoeringsomgevingen te bouwen op een [builder](../rte/builder.html) (vanaf 7.8.0) | Alleen admins |
| `manageBuilders` | Builders toevoegen, wijzigen, goedkeuren, afwijzen en verwijderen (vanaf 7.8.0). Vóór 7.14.0 aanvaardde de server deze acties alleen van een admin | Alleen admins |
| **Jobs** | | |
| `showJobs` | De jobpagina te zien | Aan |
| `showAllJobLogs` | De jobs van elke gebruiker te zien, niet alleen de eigen | Alleen admins |
| `manageAllJobs` | De jobs van elke gebruiker af te breken, te verwijderen en opnieuw te starten; verwijderen en opnieuw starten vereisen ook de twee instellingen hieronder (vanaf 7.3.0). Vanaf 7.14.0 worden de jobs van een formulier met `abortable: false` alleen door een admin afgebroken | Alleen admins |
| `showExtravars` | De extravars van een formulier en van een job te zien | Aan |
| `showDebugButtons` | De debugknoppen op een formulier te zien | Aan |
| `showArtifacts` | De artifacts van een job te zien: wat een AWX-job teruggeeft, of wat een playbook met `set_stats` heeft verzameld | Aan |
| `allowVerboseMode` | Jobs in verbose-modus uit te voeren | Aan |
| `allowCheckMode` | Jobs in [check-modus](../jobs/actions.html#check-mode) uit te voeren, een proefrun (vanaf 7.13.0) | Aan |
| `allowJobRelaunch` | Een job opnieuw te starten met de formuliergegevens van een eerdere uitvoering | Alleen admins |
| `allowJobDeletion` | Jobs te verwijderen: de eigen, of die van elke gebruiker met `manageAllJobs`. Zonder deze instelling blijft de jobgeschiedenis volledig (vanaf 7.3.0) | Aan |
| `allowScheduledJobs` | Terugkerende en eenmalige planningen aan te maken en te beheren, op de pagina **Planner** (zie de waarschuwing hieronder) | Alleen admins |
| `allowPlannedJobs` | Een job te plannen om eenmaal op een vast tijdstip te draaien (**Later uitvoeren**) | Aan |
| `allowStoredJobs` | De gegevens van een formulier op te slaan en later weer te laden | Aan |
| `allowStoredJobsShare` | Een [opgeslagen job](../jobs/stored-jobs.html) te delen met andere gebruikers, die hem vanuit het formulier laden; hij blijft van de eigenaar (vanaf 7.5.0) | Alleen admins |
| `allowStoredJobsViewAll` | De opgeslagen jobs te zien en te laden die andere gebruikers deelden (vanaf 7.5.0) | Alleen admins |
| `allowFileUploads` | Bestanden te uploaden via de bestandsvelden van een formulier (vanaf 7.3.0) | Aan |
| `allowApprovalDelegation` | Zijn goedkeuringen een tijdje overdragen aan een andere gebruiker, in [Profiel > Goedkeuringen](../profile/approvals/delegating.html) (vanaf 7.12.0) | Aan |
| **Toegang en integraties** | | |
| `admin` | Beheerder te zijn, zoals de leden van de rol `admin`: elk formulier, de designer, de instellingen en de gebruikers (vanaf 7.6.0) | Uit; altijd aan voor `admin`, nooit voor `default` |
| `allowLogin` | Zich aan te melden bij AnsibleForms | Aan |
| `allowChat` | De [chatassistent](../chat/) te gebruiken, als die is ingeschakeld | Aan |
| `allowMcp` | De [MCP-server](../mcp/) vanuit een AI-agent te gebruiken, als die is ingeschakeld | De `allowChat` van de rol |
| `allowApiTokens` | [API-tokens](../profile/api-token.html) voor scripts te maken, tot de langste levensduur die de instantie toestaat (vanaf 7.3.0) | Alleen admins |
| `extendedTokenExpiration` | Ook API-tokens te maken die nooit verlopen; vereist `allowApiTokens` | Uit |

---

## Instellingen die andere omvatten

Sommige instellingen omvatten andere, en de pagina van de rol toont de inbegrepen instellingen als aan en grijs:

- **`showSettings`** geeft ook `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` en `showAuditLog`.
- **`manageAllJobs`** geeft ook `showAllJobLogs`, omdat handelen op de jobs van elke gebruiker betekent dat je ze ziet.
- **De ontwerpinstellingen** tellen alleen mee met `showDesigner`, en `extendedTokenExpiration` alleen met `allowApiTokens`.
- **`allowStoredJobsShare`** en **`allowStoredJobsViewAll`** hebben alleen effect samen met `allowStoredJobs`.

Tot en met 7.2.0 liet `showAllJobLogs` een gebruiker ook de getoonde jobs afbreken en verwijderen; vanaf 7.3.0 is daarvoor `manageAllJobs` nodig. Een rol van vóór 7.3.0 met `extendedTokenExpiration` en zonder `allowApiTokens` krijgt `allowApiTokens`, zodat hij zijn tokens behoudt.

`designAllForms`, `designAllPlaybooks` en `designAllWorkflows` staan altijd aan voor admins, en wat de designer een gebruiker zonder deze instellingen toont, staat in [Beperkte ontwerpers](../designer/#limited-designers).

`admin` maakt de gebruikers van een rol beheerder, hoe de rol ook heet: ze krijgen bij het aanmelden de rol `admin`, met de standaardwaarden ervan. Alleen een beheerder zet het aan voor een rol met leden, of voegt leden toe aan zo'n rol, en het opslaan van rollen waardoor de beheerder die opslaat geen beheerder meer zou zijn, wordt geweigerd.

---

## Hoe meerdere rollen samengaan

**Alleen admins** betekent aan voor gebruikers met de rol `admin`, en uit voor alle anderen. Als een gebruiker met meerdere rollen overeenkomt, worden de instellingen als volgt gecombineerd:

- **Tussen de rollen van de gebruiker** is een instelling alleen aan als elke rol die haar instelt het eens is: een expliciete `false` wint. `admin` is de uitzondering: één rol die haar geeft, is genoeg.
- **De rol `default`** vult de instellingen aan die geen van de andere rollen van de gebruiker instelt, zodat hij standaardwaarden voor iedereen kan bevatten.
- **Instellingen die nergens zijn ingesteld** nemen de standaardwaarde uit de tabel.

`showExtraVars`, met een hoofdletter V, wordt geaccepteerd als andere schrijfwijze van `showExtravars`; als een van beide schrijfwijzen `false` is, staat de instelling uit.

---

## Instellingen om voorzichtig toe te kennen

Twee instellingen kunnen meer schade aanrichten dan hun naam doet vermoeden, de ene door wat ze geeft en de andere door wat ze afneemt.

{: .warning }
> Behandel `allowScheduledJobs` als een instelling op adminniveau. Planningen zijn geen eigendom van de gebruiker die ze heeft aangemaakt: elke gebruiker met de instelling ziet alle planningen en kan ze wijzigen. Een planning draait ook met adminrechten, voor elk formulier, ongeacht de eigen toegang van de maker. Geef haar alleen aan rollen die je als admins zou vertrouwen.

{: .warning }
> `allowLogin: false` op de rol `default` sluit elke gebruiker buiten wiens andere rollen geen `allowLogin: true` instellen, inclusief de admins. Geef haar terug aan de rollen die zich moeten aanmelden voordat je opslaat. De app weigert een opslag die de aanmelding of de instellingen zou uitschakelen van de admin die opslaat, maar niet van de andere admins, en een wijziging in git wordt hier niet op gecontroleerd.
