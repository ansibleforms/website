---
layout: default
title: Configuratie
parent: Omgevingsvariabelen
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configuratie
{: .no_toc }

De configuratie-seed, waar de inhoud van de Designer wordt bewaard, git en ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Wijzig deze om de configuratie in een configuratie-seed te declareren en om git of ytt-templates te gebruiken.

---

## Voorbeeld

Pas een gekoppelde configuratie-seed toe en controleer hem elke vijf minuten. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Een ongeldige seed verhindert dat de server start. Zie [Configuratie-seed](../seed/) voor het bestandsformaat.

---

## Waar de inhoud van de Designer wordt bewaard

Sinds 7.11.0 wordt de inhoud van de Designer in de database bewaard: de formulieren, de rollen, de categorieën, de constanten, de workflows, de variabelenbestanden, de inventarissen en de uitvoeringsomgevingen. De playbooks blijven bestanden, in [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) of in de working tree van een repository.

| Inhoud | Waar ze vandaan komt |
|---|---|
| De bestanden van een repository | Haar working tree, na elke clone, pull en push in de database gelezen. Een opslag in de Designer schrijft het bestand ook in de working tree, dus **Push** commit het |
| Lokale bestanden | Alleen de database. Elk bewaart zijn laatste tien versies, en **Terugzetten** van de Designer zet ze terug uit een back-up |

De lokale inventarissen en variabelenbestanden worden bij elke wijziging ook naar [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) en [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) geschreven, voor een runner die de bestanden van de app deelt en een playbook dat er een via zijn pad leest.

### Upgraden naar 7.11.0
{: .no_toc }

De eerste start van 7.11.0 importeert de inhoud van vroeger eenmalig, na de back-up van de upgrade:

1. De basisconfiguratie, haar kopie in de database als ze daar werd bewaard, anders het `config.yaml` van een formulierenrepository, anders het bestand op `CONFIG_PATH`: haar rollen, categorieën en constanten worden lokale bestanden `roles.yaml`, `categories.yaml` en `constants.yaml`, tenzij een repository die sleutel al geeft.
2. De lokale mappen: `FORMS_FOLDER_PATH` (als geen repository voor formulieren wordt gebruikt), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` en `CONSTANTS_PATH`.
3. De formulieren die in `FORMS_STAGING_PATH` wachten, verplaatst naar de eerste formulierenrepository.

Er wordt niets van schijf verwijderd, en de import draait niet opnieuw. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` en `OLD_BACKUP_DAYS` zijn verouderd: de server logt bij zijn start een waarschuwing zolang er een is ingesteld, en ze verdwijnen in 8.0. Instellingen > Algemeen heeft geen tabblad **Configuratie** meer; **Config seed file** staat op het tabblad **Server**.

`GET /api/v2/settings/config` geeft de rollen nog steeds terug als `config_yaml`, voor Instellingen > Rollen; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` en `GET /api/v2/config/mode` antwoorden `410 Gone`.

---

## Variabelen

Elke variabele van deze groep, met het type, de standaardwaarde en de beschrijving:

{% include env_vars_table.html group="configuration" %}
