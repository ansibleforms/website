---
layout: default
title: "Configuratie"
parent: "Omgevingsvariabelen"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configuratie
{: .no_toc }

De config seed, waar de configuratie wordt bewaard, git en ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Wijzig deze om te bepalen waar de configuratie vandaan komt: een config seed, de database, git of ytt-templates.

---

## Voorbeeld

Pas een gekoppelde config seed toe en controleer hem elke vijf minuten. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Een ongeldige seed verhindert dat de server start. Zie [Config seed](../seed/) voor het bestandsformaat.

---

## Waar de rollen, categorieën en constanten worden bewaard

De rollen, de categorieën en de constanten worden elk uit hun eigen bestanden gelezen, in deze volgorde:

1. De repository met het gebruikstype **Rollen**, **Categorieën** of **Constanten**: haar bestanden die `controller_roles:`, `controller_categories:` of `controller_constants:` geven, anders het gecombineerde bestand van vroeger in haar hoofdmap (verouderd).
2. Anders de bestanden van zijn lokale map die die sleutel geven: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) of [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Anders wat er in `config.yaml` over is (verouderd, zie hieronder).

Zie [Configuratie in git](../repositories/config-as-code.html#roles-categories-and-constants), [Rollen](../repositories/roles.html), [Categorieën](../repositories/categories.html) en [Constanten](../repositories/constants.html).

### config.yaml is verouderd
{: .no_toc }

Sinds 7.11.0 is `config.yaml` verouderd, en in 8.0 wordt het niet meer gelezen. Bij het starten verplaatst de app, na een herstelpunt, haar `roles:`, `categories:` en `constants:` naar `roles.yaml` van `ROLES_PATH`, `categories.yaml` van `CATEGORIES_PATH` en `constants.yaml` van `CONSTANTS_PATH`, met hun commentaar. Hetzelfde doet ze met de kopie die [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE) in de database bewaart. Een sleutel wordt alleen verplaatst zolang geen repository hem bevat en zijn map nog geen bestand heeft dat hem geeft.

Wat niet verplaatst kan worden, blijft in `config.yaml` en wordt daaruit gelezen tot 8.0, zoals het serverlogboek meldt: een ytt-sjabloon, of een bestand dat de app niet kan schrijven, zoals een bestand gekoppeld uit een ConfigMap. Verplaats zulke sleutels met de hand naar eigen bestanden, of naar een repository die ervoor gebruikt wordt.

`CONFIG_PATH` en `ENABLE_CONFIG_IN_DATABASE` loggen bij het starten een waarschuwing zolang ze zijn ingesteld, net als elke aanroep van `PUT /api/v2/settings/importConfig` en `PUT /api/v2/settings/exportConfig`. **Instellingen > Systeem > Algemeen** heeft geen tabblad **Configuratie** meer: **Config seed file** staat op zijn tabblad **Server**, waarmee de pagina opent.

---

## Variabelen

Elke variabele van deze groep, met het type, de standaardwaarde en de beschrijving:

{% include env_vars_table.html group="configuration" %}
