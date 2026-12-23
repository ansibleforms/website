---
layout: default
title: "Configuració"
parent: "Variables d'entorn"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configuració
{: .no_toc }

El config seed, on es desa la configuració, git i ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Canvia aquestes variables per decidir d'on surt la configuració: un config seed, la base de dades, git o plantilles ytt.

---

## Exemple

Aplica un config seed muntat i comprova'l cada cinc minuts. A `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Un seed no vàlid impedeix que el servidor arrenqui. Vegeu [Config seed](../seed/) per al format del fitxer.

---

## On es desen els rols, les categories i les constants

Els rols, les categories i les constants es llegeixen cadascun dels seus propis fitxers, en aquest ordre:

1. El repositori amb el tipus d'ús **Rols**, **Categories** o **Constants**: els seus fitxers que donen `controller_roles:`, `controller_categories:` o `controller_constants:`, i si no el fitxer combinat d'abans a la seva arrel (obsolet).
2. Si no, els fitxers de la seva carpeta local que donen aquesta clau: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Si no, el que queda a `config.yaml` (obsolet, vegeu més avall).

Vegeu [Configuració a git](../repositories/config-as-code.html#roles-categories-and-constants), [Rols](../repositories/roles.html), [Categories](../repositories/categories.html) i [Constants](../repositories/constants.html).

### config.yaml és obsolet
{: .no_toc }

Des de la 7.11.0 `config.yaml` és obsolet, i a la 8.0 ja no es llegeix. En arrencar, després d'un punt de restauració, l'aplicació mou els seus `roles:`, `categories:` i `constants:` a `roles.yaml` de `ROLES_PATH`, `categories.yaml` de `CATEGORIES_PATH` i `constants.yaml` de `CONSTANTS_PATH`, amb els seus comentaris. Fa el mateix amb la còpia desada a la base de dades per [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Una clau només es mou mentre cap repositori no la conté i la seva carpeta encara no té cap fitxer que la doni.

El que no es pot moure es queda a `config.yaml` i s'hi llegeix fins a la 8.0, tal com indica el registre del servidor: una plantilla ytt, o un fitxer que l'aplicació no pot escriure, com un de muntat des d'un ConfigMap. Mou aquestes claus a mà a fitxers propis, o a un repositori fet servir per a elles.

`CONFIG_PATH` i `ENABLE_CONFIG_IN_DATABASE` escriuen un avís al registre en arrencar mentre estan definides, igual que cada crida a `PUT /api/v2/settings/importConfig` i `PUT /api/v2/settings/exportConfig`. **Configuració > Sistema > General** ja no té la pestanya **Configuració**: **Config seed file** es mostra a la seva pestanya **Servidor**, amb la qual s'obre.

---

## Variables

Totes les variables d'aquest grup, amb el seu tipus, el seu valor predeterminat i la seva descripció:

{% include env_vars_table.html group="configuration" %}
