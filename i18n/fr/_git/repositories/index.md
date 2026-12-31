---
layout: default
title: "Dépôts git"
nav_order: 1
has_children: true
has_toc: false
redirect_from:
  - /repositories.html
permalink: /repositories/
translated_from: 6762398b920d65890ce2fa58569de1eaac0aaee9
---

# Dépôts git
{: .no_toc }

Conserver les formulaires, les playbooks, les paramètres et les connexions dans git
{: .fs-6 .fw-300 }

---

Pour les admins qui conservent formulaires, playbooks et configuration de l'application dans git : ce qu'un dépôt peut contenir et quelle source l'emporte.

---

## À quoi sert un dépôt

Un dépôt est un dépôt git distant qu'AnsibleForms clone et tient à jour, et ses types d'usage disent ce que l'application en tire. Depuis la 7.8.0, l'étape **Utilisation** d'un dépôt liste les types d'usage sous six rubriques : **Designer**, **Jobs**, **Système**, **Apparence**, **Accès** et **Connexions**. Les types de **Designer** sont les fichiers que l'application lit tels quels :

| Type d'usage | Ce qu'AnsibleForms y lit | Où dans le dépôt |
|---|---|---|
| **Formulaires** | Les fichiers de formulaires, que le concepteur y enregistre aussi, et leurs fichiers de variables | `forms`, ou la racine ; fichiers de variables dans `vars` |
| **Playbooks** | Les playbooks Ansible qu'exécutent les jobs | `playbooks`, ou la racine |
| **Workflows** | Les fichiers de [workflow](../workflows/), que le concepteur y enregistre aussi | n'importe quel dossier |
| **Inventaires** | Un inventaire, nommé d'après le dépôt, qu'un formulaire désigne avec `inventory:` | la racine : `inventory.yaml`, `group_vars`, `host_vars` |
| **Environnements d'exécution** | Les [environnements d'exécution](../rte/designer.html) qu'un builder construit, que le concepteur y réécrit aussi ; depuis la 7.9.0 | n'importe quel dossier : les fichiers qui donnent `runner_execution_environments:` |
| **Types d'identifiants** | Les [types d'identifiants personnalisés](../credentials/custom-types.html), que le designer y enregistre aussi ; depuis la 7.15.0 | n'importe quel dossier : les fichiers donnant `controller_credential_types:` |
| **Catégories**, **Constantes** | Les catégories et les constantes, que le concepteur enregistre aussi dans leur fichier | le fichier qui donne `controller_categories:` ou `controller_constants:` |

Chaque autre type conserve des paramètres, des utilisateurs ou des connexions de l'application dans des fichiers YAML, lus et écrits dans les deux sens : les planifications, les paramètres Général, les pages Apparence, les utilisateurs, groupes et rôles, les méthodes de connexion, les identifiants, les runners et les autres connexions. Ils sont décrits dans [Configuration dans git](config-as-code.html).

**Formulaires**, **Types d'identifiants**, **Playbooks**, **Workflows**, **Inventaires** et **Environnements d'exécution** peuvent être cochés sur plusieurs dépôts, et chaque autre type sur un seul dépôt au plus. Un formulaire exécute les playbooks du premier dépôt **Playbooks**, sauf s'il nomme le sien avec `playbookRepository`. Chaque dépôt est cloné dans un sous-dossier qui porte son nom, sous [`REPO_PATH`](../customization/paths.html#env_REPO_PATH).

L'interrupteur **Utiliser pour la configuration ?** d'avant la 7.8.0 est remplacé par **Rôles**, **Catégories** et **Constantes**, chacun lu depuis le fichier qui donne sa clé ; le fichier combiné d'avant d'un dépôt est encore lu, mais obsolète (voir [Rôles, catégories et constantes](config-as-code.html#roles-categories-and-constants)), et chacun a sa page : [Rôles](roles.html), [Catégories](categories.html), [Constantes](constants.html).

### Un seul dépôt pour tout

Un seul dépôt peut contenir les formulaires, les fichiers de variables, la configuration et les playbooks, avec les types d'usage cochés et un sous-dossier par type.

```
forms-repo/
├── config/            # categories.yaml, constants.yaml, roles.yaml
├── forms/             # form files (*.yaml)
├── playbooks/         # Ansible playbooks and roles
└── vars/              # vars files used by forms
```

### Un dépôt par usage

Des dépôts séparés permettent aux équipes de posséder leur partie, chacun avec ses propres types d'usage et les fichiers directement à la racine.

| Dépôt | Types d'usage | Contenu à la racine |
|---|---|---|
| `af-platform` | **Rôles**, **Catégories**, **Constantes**, **Identifiants**, **Runners** | `roles.yaml`, `categories.yaml`, `constants.yaml`, `connections.yaml` |
| `af-forms-network`, `af-forms-storage` | **Formulaires** | Les fichiers de formulaires de chaque équipe, fusionnés en une seule liste |
| `af-playbooks` | **Playbooks** | Les playbooks et les rôles |

Les fichiers de variables viennent du dossier `vars` du premier dépôt de formulaires qui en a un.

---

## Comment les dépôts se combinent avec les dossiers locaux

Le contenu d'un dépôt remplace le dossier local correspondant ; ce tableau résume d'où chaque type de fichier est lu.

| Contenu | Lu depuis, la première correspondance l'emporte |
|---|---|
| Rôles, catégories, constantes | Chaque clé séparément : 1. le fichier qui donne `controller_roles:`, `controller_categories:` ou `controller_constants:` dans le dépôt ayant ce type d'usage <br> 2. le fichier combiné d'avant de ce dépôt (obsolète) <br> 3. les fichiers de son dossier local : [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH) (depuis la 7.11.0), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) ou [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) (depuis la 7.9.0) <br> 4. ce qui reste dans `config.yaml` (obsolète depuis la 7.11.0, voir [Où sont conservés les rôles, les catégories et les constantes](../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)) |
| Formulaires | Chaque dépôt **Formulaires** plus `FORMS_STAGING_PATH` ; [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) uniquement s'il n'y en a aucun |
| Playbooks | Le dépôt **Playbooks** que le formulaire nomme avec `playbookRepository`, sinon le premier, à défaut [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) |
| Fichiers de variables | Le dossier `vars` du premier dépôt **Formulaires** qui en a un, sinon [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) |
| Workflows | Chaque dépôt **Workflows** plus [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), ensemble |
| Inventaires | Chaque dépôt **Inventaires**, un inventaire chacun, plus les [inventaires locaux](../designer/#local-inventories), ensemble |
| Environnements d'exécution | Chaque dépôt **Environnements d'exécution**, ensemble ; ils n'ont pas de dossier local |
| Types d'identifiants | Tous les dépôts **Types d'identifiants**, ensemble ; ils n'ont pas de dossier local |

Les formulaires de plusieurs dépôts sont lus dans l'ordre où les dépôts ont été ajoutés. Quand deux d'entre eux contiennent un formulaire portant le même nom, la copie du dépôt ajouté en premier est utilisée, et un avertissement nomme les deux copies : gardez donc des noms de formulaire uniques entre les dépôts.

---

## Dépannage

La plupart des problèmes apparaissent dans la colonne **Pull** et dans **Afficher la sortie du dernier pull** (ou **Afficher la sortie du dernier push**), qui contiennent le message d'erreur de git lui-même.

- [Le clonage ou le pull d'un dépôt échoue](../troubleshooting.html#a-repository-clone-or-pull-failed) : authentification, hôtes connus et modifications locales.
- [Le dépôt de formulaires n'est pas encore cloné](../troubleshooting.html#the-forms-repository-is-not-cloned-yet) : le concepteur ne peut pas enregistrer avant le premier clonage.
- Un dépôt bloqué en `running` est remis à `failed` : après un redémarrage, au démarrage suivant ; en moins d'une minute dès que le nœud qui exécute son opération git cesse de répondre pendant 2 minutes ; et dans tous les cas après 2 heures. Relancez **Pull**.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Ajouter un dépôt](adding.html) | La page Dépôts, chaque champ d'un dépôt, et la déclaration d'un dépôt dans le seed de configuration |
| [Authentification](authentication.html) | HTTPS avec un jeton, SSH avec la clé générée, et commandes git personnalisées |
| [Récupérer les modifications](pulling.html) | Pulls planifiés, manuels et via l'API, et modifications locales |
| [Concepteur et push](designer.html) | Modifier des formulaires dans le concepteur et les pousser vers le dépôt |
| [La structure propre à Ansible](ansible-layout.html) | Conserver les playbooks et les inventaires dans les dossiers qu'utilise Ansible lui-même |

Ce que contient un dépôt est décrit avec son sujet :

| Page | Contenu |
|---|---|
| [Configuration dans git](config-as-code.html) | Chaque paramètre conservé dans un dépôt git, lu et écrit dans les deux sens |
| [Rôles](roles.html) | Associer utilisateurs et groupes à des rôles, conservés sous `controller_roles:` |
| [Catégories](categories.html) | Regrouper les formulaires de la page Formulaires, conservées sous `controller_categories:` |
| [Constantes](constants.html) | Des valeurs que chaque formulaire peut réutiliser, conservées sous `controller_constants:` |
