---
layout: default
title: Configurazione
parent: Variabili d'ambiente
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configurazione
{: .no_toc }

Il config seed, dove si conserva il contenuto del Designer, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modificale per dichiarare la configurazione in un config seed e per usare git o template ytt.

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

## Dove si conserva il contenuto del Designer

Dalla 7.11.0 il contenuto del Designer è conservato nel database: i moduli, i ruoli, le categorie, le costanti, i workflow, i file di variabili, gli inventari e gli execution environment. I playbook restano file, in [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) o nella copia di lavoro di un repository.

| Contenuto | Da dove arriva |
|---|---|
| I file di un repository | La sua copia di lavoro, letta nel database dopo ogni clone, pull e push. Un salvataggio nel Designer scrive il file anche nella copia di lavoro, così **Push** lo invia con un commit |
| I file locali | Solo il database. Ognuno conserva le sue ultime dieci versioni, e il **Ripristina** del Designer li rimette a posto da un backup |

Gli inventari e i file di variabili locali vengono scritti anche in [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) e [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) a ogni modifica, per un runner che condivide i file dell'app e per un playbook che ne legge uno dal suo percorso.

### Aggiornare alla 7.11.0
{: .no_toc }

Il primo avvio della 7.11.0 importa una sola volta il contenuto di prima, dopo il backup dell'aggiornamento:

1. La configurazione di base, la sua copia nel database quando era conservata lì, altrimenti il `config.yaml` di un repository di moduli, altrimenti il file in `CONFIG_PATH`: i suoi ruoli, le categorie e le costanti diventano i file locali `roles.yaml`, `categories.yaml` e `constants.yaml`, a meno che un repository non dia già quella chiave.
2. Le cartelle locali: `FORMS_FOLDER_PATH` (quando nessun repository è usato per i moduli), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` e `CONSTANTS_PATH`.
3. I moduli in attesa in `FORMS_STAGING_PATH`, spostati nel primo repository di moduli.

Nulla su disco viene eliminato, e l'importazione non si ripete. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` e `OLD_BACKUP_DAYS` sono deprecate: il server registra un avviso all'avvio finché una è impostata, e spariscono nella 8.0. Impostazioni > Generale non ha più una scheda **Configurazione**; **Config seed file** è nella sua scheda **Server**.

`GET /api/v2/settings/config` restituisce ancora i ruoli come `config_yaml`, per Impostazioni > Ruoli; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` e `GET /api/v2/config/mode` rispondono `410 Gone`.

---

## Variabili

Ogni variabile di questo gruppo, con il suo tipo, il valore predefinito e la descrizione:

{% include env_vars_table.html group="configuration" %}
