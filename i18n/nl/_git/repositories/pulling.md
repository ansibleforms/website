---
layout: default
title: "Wijzigingen pullen"
parent: "Git-repositories"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Wijzigingen pullen
{: .no_toc }

Geplande, handmatige en API-pulls, en lokale wijzigingen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wijzigingen pullen

Een repository wordt gepulld volgens haar schema, bij het starten, vanaf de pagina of via de API; er is geen webhook-endpoint. Vanaf 7.9.0 wordt een repository die uit staat door geen van die gepulld (zie [Een repository uitschakelen](adding.html#turning-a-repository-off)).

| Aanleiding | Hoe |
|---|---|
| Schema | **Geplande pull inschakelen** en een **Pull-schema**, bijvoorbeeld `0 * * * *` voor elk uur |
| Start | **Pullen bij het starten van de app** kloont de repository, of pullt haar als ze al gekloond is |
| Instellingenpagina | **Pull** in het menu van de rij, of **Alles pullen** boven de lijst (ernaast pusht **Alles pushen**, vanaf 7.7.0, elke repository met wijzigingen die nog niet gepusht zijn) |
| Designer | **Laden (repository)**, de knop Opnieuw laden van Formulieren, Categorieën en Constanten, die de formulierenrepositories pullt en de designer opnieuw laadt; het nemen van de designer-vergrendeling pullt ook eerst elke formulierenrepository |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` of `showConnectionsSettings`) of `POST /api/v2/forms-repos/pull/<name>` (zie hieronder) |

Vanaf 7.11.0 telt een repository waarvan de laatste pull mislukte mee in de [bel](../notifications/in-the-app.html#the-bell) in de kopbalk, tot een pull slaagt.

### Pullen vanuit een pipeline of een webhook

AnsibleForms heeft geen aparte webhook-ontvanger, maar een CI-job of een webhook van een git-server kan het pull-endpoint aanroepen.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Maak het token aan zoals beschreven in [API-tokens](../profile/api-token.html), voor een gebruiker van wie de rol `showSettings` of `showConnectionsSettings` heeft. `/api/v2/forms-repos/pull/<name>` vereist in plaats daarvan `showDesigner` en `allowFormDesign`, met de designer ingeschakeld ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` geeft de `head`, de `pull_status` en de `pull_output` terug, zodat een pipeline kan controleren welke commit de instantie na een pull draait.

### Lokale wijzigingen

Een pull overschrijft nooit werk dat nog niet is gepusht: elke pull controleert eerst de werkmap, op wijzigingen die niet zijn gecommit en op commits die niet zijn gepusht.

| Pull | Met wijzigingen die nog niet zijn gepusht |
|---|---|
| Volgens haar schema | Overgeslagen, en ook zolang iemand de designer-vergrendeling heeft |
| **Alles pullen** | Overgeslagen, met de repository genoemd in een bericht; de andere worden gepulld |
| **Pull**, of de API | Geweigerd (`409` in de API), met het bericht hieronder |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Push de wijzigingen, of gooi ze weg met **Resetten** in het menu van de rij, dat de working tree verwijdert en opnieuw kloont.
