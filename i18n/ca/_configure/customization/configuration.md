---
layout: default
title: Configuració
parent: Variables d'entorn
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configuració
{: .no_toc }

La llavor de configuració, on es desa el contingut del Dissenyador, git i ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Canvia aquestes variables per declarar la configuració en una llavor de configuració i per fer servir git o plantilles ytt.

---

## Exemple

Aplica una llavor de configuració muntada i comprova-la cada cinc minuts. A `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Una llavor no vàlida impedeix que el servidor arrenqui. Vegeu [Llavor de configuració](../seed/) per al format del fitxer.

---

## On es desa el contingut del Dissenyador

Des de la 7.11.0 el contingut del Dissenyador es desa a la base de dades: els formularis, els rols, les categories, les constants, els workflows, els fitxers de variables, els inventaris i els entorns d'execució. Els playbooks continuen sent fitxers, a [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) o a la còpia de treball d'un repositori.

| Contingut | D'on surt |
|---|---|
| Els fitxers d'un repositori | La seva còpia de treball, llegida a la base de dades després de cada clone, pull i push. Un desat al Dissenyador també escriu el fitxer a la còpia de treball, de manera que **Push** el confirma |
| Els fitxers locals | Només la base de dades. Cadascun conserva les seves deu últimes versions, i **Restaura** del Dissenyador les recupera d'una còpia de seguretat |

Els inventaris i els fitxers de variables locals també s'escriuen a [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) i [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) a cada canvi, per a un runner que comparteix els fitxers de l'aplicació i un playbook que en llegeix un pel seu camí.

### Actualitzar a la 7.11.0
{: .no_toc }

El primer inici de la 7.11.0 importa una sola vegada el contingut d'abans, després de la còpia de seguretat de l'actualització:

1. La configuració base, la seva còpia a la base de dades quan s'hi desava, si no el `config.yaml` d'un repositori de formularis, si no el fitxer de `CONFIG_PATH`: els seus rols, categories i constants es converteixen en els fitxers locals `roles.yaml`, `categories.yaml` i `constants.yaml`, tret que un repositori ja doni aquesta clau.
2. Les carpetes locals: `FORMS_FOLDER_PATH` (quan no es fa servir cap repositori per als formularis), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` i `CONSTANTS_PATH`.
3. Els formularis que esperen a `FORMS_STAGING_PATH`, moguts al primer repositori de formularis.

No se suprimeix res del disc, i la importació no es torna a executar. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` i `OLD_BACKUP_DAYS` són obsolets: el servidor registra un avís en arrencar mentre n'hi hagi una de definida, i desapareixen a la 8.0. Configuració > General ja no té la pestanya **Configuració**; **Config seed file** és a la pestanya **Servidor**.

`GET /api/v2/settings/config` encara retorna els rols com a `config_yaml`, per a Configuració > Rols; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` i `GET /api/v2/config/mode` responen `410 Gone`.

---

## Variables

Totes les variables d'aquest grup, amb el seu tipus, el seu valor predeterminat i la seva descripció:

{% include env_vars_table.html group="configuration" %}
