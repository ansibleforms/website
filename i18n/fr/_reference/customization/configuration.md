---
layout: default
title: "Configuration"
parent: "Variables d'environnement"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configuration
{: .no_toc }

Le seed de configuration, l'endroit où la configuration est conservée, git et ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modifiez-les pour décider d'où vient la configuration : un seed de configuration, la base de données, git ou des modèles ytt.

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

## Où sont conservés les rôles, les catégories et les constantes

Les rôles, les catégories et les constantes sont lus chacun depuis leurs propres fichiers, dans cet ordre :

1. Le dépôt ayant le type d'usage **Rôles**, **Catégories** ou **Constantes** : ses fichiers qui donnent `controller_roles:`, `controller_categories:` ou `controller_constants:`, à défaut le fichier combiné d'avant à sa racine (obsolète).
2. Sinon, les fichiers de son dossier local qui donnent cette clé : [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) ou [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Sinon, ce qui reste dans `config.yaml` (obsolète, voir plus bas).

Voir [Configuration dans git](../repositories/config-as-code.html#roles-categories-and-constants), [Rôles](../repositories/roles.html), [Catégories](../repositories/categories.html) et [Constantes](../repositories/constants.html).

### config.yaml est obsolète
{: .no_toc }

Depuis la 7.11.0, `config.yaml` est obsolète, et il n'est plus lu en 8.0. Au démarrage, après un point de restauration, l'application déplace ses `roles:`, `categories:` et `constants:` dans `roles.yaml` de `ROLES_PATH`, `categories.yaml` de `CATEGORIES_PATH` et `constants.yaml` de `CONSTANTS_PATH`, avec leurs commentaires. Elle fait de même avec la copie conservée en base de données par [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Une clé n'est déplacée que tant qu'aucun dépôt ne la contient et que son dossier n'a pas encore de fichier qui la donne.

Ce qui ne peut pas être déplacé reste dans `config.yaml` et y est lu jusqu'à la 8.0, comme l'indique le journal du serveur : un modèle ytt, ou un fichier que l'application ne peut pas écrire, comme un fichier monté depuis une ConfigMap. Déplacez ces clés à la main dans leurs propres fichiers, ou dans un dépôt qui leur est dédié.

`CONFIG_PATH` et `ENABLE_CONFIG_IN_DATABASE` écrivent un avertissement au démarrage tant qu'elles sont définies, de même que chaque appel de `PUT /api/v2/settings/importConfig` et `PUT /api/v2/settings/exportConfig`. **Paramètres > Système > Général** n'a plus d'onglet **Configuration** : **Seed de configuration** se trouve dans son onglet **Serveur**, celui sur lequel la page s'ouvre.

---

## Variables

Toutes les variables de ce groupe, avec leur type, leur valeur par défaut et leur description :

{% include env_vars_table.html group="configuration" %}
