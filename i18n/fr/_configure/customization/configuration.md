---
layout: default
title: Configuration
parent: Variables d'environnement
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configuration
{: .no_toc }

Le seed de configuration, l'endroit où le contenu du concepteur est conservé, git et ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modifiez-les pour déclarer la configuration dans un seed de configuration, et pour utiliser git ou des modèles ytt.

---

## Exemple

Appliquer un seed de configuration monté et le vérifier toutes les cinq minutes. Dans `docker-compose.yml` :

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Un seed invalide empêche le serveur de démarrer. Voir [Seed de configuration](../seed/) pour le format du fichier.

---

## Où le contenu du concepteur est conservé

Depuis la 7.11.0, le contenu du concepteur est conservé dans la base de données : les formulaires, les rôles, les catégories, les constantes, les workflows, les fichiers de variables, les inventaires et les environnements d'exécution. Les playbooks restent des fichiers, dans [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) ou dans l'arbre de travail d'un dépôt.

| Contenu | D'où il vient |
|---|---|
| Les fichiers d'un dépôt | Son arbre de travail, lu dans la base de données après chaque clone, pull et push. Un enregistrement dans le concepteur écrit aussi le fichier dans l'arbre de travail, si bien que **Push** le commite |
| Les fichiers locaux | La base de données seule. Chacun garde ses dix dernières versions, et **Restaurer** dans le concepteur les remet depuis une sauvegarde |

Les inventaires et les fichiers de variables locaux sont aussi écrits dans [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) et [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) à chaque modification, pour un runner qui partage les fichiers de l'application et un playbook qui en lit un par son chemin.

### Passer à la 7.11.0
{: .no_toc }

Le premier démarrage de la 7.11.0 importe une fois le contenu d'avant, après la sauvegarde de la mise à jour :

1. La configuration de base, sa copie en base de données quand elle y était conservée, sinon le `config.yaml` d'un dépôt de formulaires, sinon le fichier de `CONFIG_PATH` : ses rôles, catégories et constantes deviennent les fichiers locaux `roles.yaml`, `categories.yaml` et `constants.yaml`, sauf si un dépôt donne déjà cette clé.
2. Les dossiers locaux : `FORMS_FOLDER_PATH` (quand aucun dépôt n'est utilisé pour les formulaires), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` et `CONSTANTS_PATH`.
3. Les formulaires qui attendent dans `FORMS_STAGING_PATH`, déplacés dans le premier dépôt de formulaires.

Rien n'est supprimé sur le disque, et l'import ne se relance pas. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` et `OLD_BACKUP_DAYS` sont dépréciées : le serveur journalise un avertissement à son démarrage tant que l'une est définie, et elles disparaissent dans la 8.0. Paramètres > Général n'a plus d'onglet **Configuration** ; le **fichier du seed de configuration** est dans son onglet **Serveur**.

`GET /api/v2/settings/config` renvoie toujours les rôles sous la forme `config_yaml`, pour Paramètres > Rôles ; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` et `GET /api/v2/config/mode` répondent `410 Gone`.

---

## Variables

Toutes les variables de ce groupe, avec leur type, leur valeur par défaut et leur description :

{% include env_vars_table.html group="configuration" %}
