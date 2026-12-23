---
layout: default
title: "Configurazione"
parent: "Variabili d'ambiente"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configurazione
{: .no_toc }

Il config seed, dove si conserva la configurazione, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modificale per decidere da dove arriva la configurazione: un config seed, il database, git o template ytt.

---

## Esempio

Applica un config seed montato e controllalo ogni cinque minuti. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Un seed non valido impedisce l'avvio del server. Vedi [Config seed](../seed/) per il formato del file.

---

## Dove sono conservati ruoli, categorie e costanti

I ruoli, le categorie e le costanti sono letti ciascuno dai propri file, in questo ordine:

1. Il repository con il tipo di utilizzo **Ruoli**, **Categorie** o **Costanti**: i suoi file che danno `controller_roles:`, `controller_categories:` o `controller_constants:`, altrimenti il file combinato di prima nella sua radice (deprecato).
2. Altrimenti, i file della sua cartella locale che danno quella chiave: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Altrimenti, ciò che resta in `config.yaml` (deprecato, vedi sotto).

Vedi [Configurazione in git](../repositories/config-as-code.html#roles-categories-and-constants), [Ruoli](../repositories/roles.html), [Categorie](../repositories/categories.html) e [Costanti](../repositories/constants.html).

### config.yaml è deprecato
{: .no_toc }

Dalla 7.11.0 `config.yaml` è deprecato, e nella 8.0 non viene più letto. All'avvio, dopo un punto di ripristino, l'app sposta i suoi `roles:`, `categories:` e `constants:` in `roles.yaml` di `ROLES_PATH`, `categories.yaml` di `CATEGORIES_PATH` e `constants.yaml` di `CONSTANTS_PATH`, con i loro commenti. Fa lo stesso con la copia conservata nel database da [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Una chiave viene spostata solo finché nessun repository la contiene e la sua cartella non ha ancora un file che la dia.

Ciò che non si può spostare resta in `config.yaml` e viene letto da lì fino alla 8.0, come indicato nel log del server: un modello ytt, o un file che l'app non può scrivere, come uno montato da una ConfigMap. Sposta queste chiavi a mano in file propri, o in un repository usato per loro.

`CONFIG_PATH` e `ENABLE_CONFIG_IN_DATABASE` scrivono un avviso all'avvio finché sono impostate, e così ogni chiamata di `PUT /api/v2/settings/importConfig` e `PUT /api/v2/settings/exportConfig`. **Impostazioni > Sistema > Generale** non ha più la scheda **Configurazione**: **Config seed file** si trova nella sua scheda **Server**, quella su cui si apre.

---

## Variabili

Ogni variabile di questo gruppo, con il suo tipo, il valore predefinito e la descrizione:

{% include env_vars_table.html group="configuration" %}
