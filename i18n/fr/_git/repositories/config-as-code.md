---
layout: default
title: "Configuration dans git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configuration dans git
{: .no_toc }

Chaque paramètre conservé dans un dépôt git, lu et écrit dans les deux sens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins qui veulent les paramètres, les utilisateurs et les connexions d'AnsibleForms revus et versionnés dans git, depuis la 7.8.0.

---

## Les types d'usage

L'étape **Utilisation** d'un dépôt, dans son assistant et dans l'onglet **Utilisation** de sa page, dit ce que l'application en tire. Les types sont regroupés sous six rubriques, chacune avec le nombre de types qu'elle contient, par exemple **Designer (8)**. Chaque type a sa propre case à cocher et une courte ligne qui dit ce que le dépôt contient pour lui ; la case d'une rubrique coche ou décoche chaque type de cette rubrique qui peut être coché.

| Rubrique | Types d'usage (drapeau) |
|---|---|
| **Designer** | **Catégories** (`use_for_categories`), **Constantes** (`use_for_constants`), **Formulaires** (`use_for_forms`), **Inventaires** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Environnements d'exécution** (`use_for_rte`, depuis la 7.9.0), **Types d'identifiants** (`use_for_credential_types`, depuis la 7.15.0) |
| **Jobs** | **Planifications** (`use_for_schedules`) |
| **Système** | **Général** (`use_for_general`, qui comprend aussi les paramètres des pages **Jobs** et **Sécurité**) et, sous **Connexions** jusqu'à la 7.13, **SSH** (`use_for_ssh`), **Assistant de chat** (`use_for_chat_assistant`) et **MCP** (`use_for_mcp`) |
| **Apparence** | **Valeurs par défaut** (`use_for_defaults`), **Logo** (`use_for_logo`), **Icône** (`use_for_icon`), **Nom** (`use_for_name`), **Liens** (`use_for_links`), **Étiquettes** (`use_for_labels`), **Annonces** (`use_for_announcements`) |
| **Accès** | **Avertissement** (`use_for_disclaimer`), **Utilisateurs** (`use_for_users`), **Groupes** (`use_for_groups`), **Rôles** (`use_for_roles`), **Délégations** (`use_for_delegations`, depuis la 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Connexions** | **Dépôts** (`use_for_repositories`), **Identifiants** (`use_for_credentials`), **Coffres de secrets** (`use_for_secret_stores`), **Registres** (`use_for_registries`, depuis la 7.9.0), **Bases de données** (`use_for_databases`), **Runners** (`use_for_runners`), **Notifications** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Traçage** (`use_for_tracing`, depuis la 7.13.0) |

**Formulaires**, **Types d'identifiants**, **Inventaires**, **Playbooks**, **Workflows** et **Environnements d'exécution** peuvent être cochés sur plusieurs dépôts. Un formulaire exécute les playbooks du premier dépôt **Playbooks**, sauf s'il nomme le sien avec `playbookRepository`. Chaque autre type appartient à un dépôt au plus, et un deuxième est refusé par l'API et par le seed de configuration. Un type qu'un autre dépôt détient apparaît coché en gris et désactivé, son infobulle nommant ce dépôt : `Already managed by the "platform" repository`.

Activer ou désactiver un type d'usage est une modification réservée à un admin, comme l'**URI** et la **Branche** (voir [Qui peut modifier un dépôt](adding.html#who-may-change-a-repository)).

---

## Où un dépôt les conserve

Un dépôt contient un type dans n'importe quel fichier YAML, de n'importe quel nom, dans n'importe quel dossier : la clé de premier niveau du fichier dit quel type il contient. Cette clé est `controller_` suivi de la clé du type : `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Seuls les environnements d'exécution en ont une autre, `runner_execution_environments:`. Chaque fichier `.yaml` ou `.yml` du dépôt est examiné, à n'importe quelle profondeur, fichiers et dossiers cachés exclus. Un fichier peut contenir plusieurs types, et un type peut être réparti sur plusieurs fichiers.

| Clé | Contient |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | une map, pour ce dont l'application n'a qu'un exemplaire ; un seul fichier au plus la donne |
| `controller_users:` | une liste d'utilisateurs, chacun retrouvé par son `type` (local quand il est omis) et son `username` |
| `controller_disclaimer:` | une liste de versions, chacune retrouvée par sa `version` |
| `controller_approval_delegations:` | une liste de délégations, chacune retrouvée par son `user` et son `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | les rôles et les catégories sous forme de listes, les constantes sous forme d'une map : voir [Rôles](roles.html), [Catégories](categories.html), [Constantes](constants.html) |
| `runner_execution_environments:` | une liste d'[environnements d'exécution](../rte/designer.html), chacun retrouvé par son `name`, unique parmi tous les dépôts (`runner_rte:` avant la 7.10.0, toujours lu) |
| `controller_credential_types:` | une liste de [types d'identifiants personnalisés](../credentials/custom-types.html), chacun trouvé par son `name`, unique dans tous les dépôts ; depuis la 7.15.0 |
| toute autre clé `controller_` | une liste d'entrées, chacune retrouvée par son `name` |

Un objet est retrouvé par son nom au sein de son type, jamais par son fichier : une entrée déplacée vers un autre fichier garde son objet. Une clé simple (`credentials:`, le `roles:` d'un fichier de requirements Galaxy, le `labels:` d'un fichier de variables) n'appartient à aucun type, et l'application ne la lit ni ne l'écrit jamais. Un formulaire n'est jamais le fichier d'un type, et une clé d'un type pour lequel le dépôt n'est pas utilisé est laissée telle quelle, avec une indication dans la sortie du pull.

### Rôles, catégories et constantes

Chacun des trois est un type d'usage à part, porté par un dépôt au plus, et a sa propre page : [Rôles](roles.html), [Catégories](categories.html) et [Constantes](constants.html).

Chacun est lu depuis les fichiers de son dépôt qui donnent sa clé au premier niveau, de n'importe quel nom et dans n'importe quel dossier ; un seul fichier peut donner les trois. Chacun peut être réparti sur plusieurs fichiers, chaque rôle, catégorie ou constante n'étant donné qu'une fois : le concepteur montre les fichiers des catégories et des constantes à côté de leurs éditeurs, où l'on ajoute un dossier ou un fichier et où l'on en supprime un. Une clé qu'aucun dépôt ne contient reste locale, dans des fichiers de son dossier local : [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) ou [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Celles que `config.yaml` contient encore, obsolète depuis la 7.11.0, y sont déplacées au démarrage.

{: .note }
> Le fichier combiné d'avant d'un dépôt, avec des clés simples `roles:`, `categories:` et `constants:`, est encore lu en 7.x pour une clé qu'aucun fichier ne donne : c'est obsolète depuis la 7.8.0 et plus lu dans la 8.0, comme le signalent le journal du serveur, la sortie du pull et la page du dépôt. Déplacez chaque clé dans un fichier à part, par exemple `roles.yaml` contenant `controller_roles:`. Depuis la 7.9.0, la configuration de base donne au démarrage ses catégories et ses constantes à leurs dossiers locaux, et garde les rôles qu'aucun dépôt ne contient.

L'interrupteur **Utiliser pour la configuration** d'avant n'existe plus : une instance mise à jour donne **Rôles**, **Catégories** et **Constantes** au dépôt qui l'avait. Le seed de configuration, les entrées `controller_repositories:` d'un dépôt et l'API acceptent encore `use_for_config` comme alias obsolète des trois, avec un avertissement.

---

## Dans les deux sens : git et l'application

Un dépôt utilisé pour un type reste synchronisé avec l'application dans les deux sens, la base de données de l'application restant ce qui s'exécute.

| Sens | Ce qui se passe |
|---|---|
| De git vers l'application | Après chaque pull, clonage ou réinitialisation du dépôt, et au démarrage du serveur, ses fichiers sont lus : un nouveau nom crée un objet, une entrée modifiée le modifie, une entrée retirée le supprime. Après une réinitialisation, un objet sans entrée est au contraire gardé dans l'application, délié du dépôt |
| De l'application vers git | Un enregistrement dans l'application écrit dans le fichier de l'entrée : seulement les champs modifiés, les commentaires, les autres clés et les autres entrées du fichier étant conservés. Un nouvel objet va à la fin du premier fichier qui donne la clé du type, sinon dans un fichier nommé d'après le type à la racine (`credentials.yaml`, `delegations.yaml`), créé pour l'occasion ; une suppression retire son entrée. Il attend le **Push** du dépôt |

Ce qu'une entrée omet, ou retire exprès, suit deux règles, les rôles, les catégories et les environnements d'exécution mis à part :

- **Une clé retirée** d'une entrée d'une liste revient à la valeur que reçoit un nouvel objet ; seul un secret est gardé. Dans un type qui est une seule map, comme `controller_defaults:`, ce que le fichier omet reste tel que l'application l'a.
- **`state: absent`** dans une entrée d'une liste supprime son objet, comme le fait le retrait de l'entrée, après une réinitialisation aussi. Le seed de configuration ne l'accepte pas.

Certaines entrées ne sont pas appliquées telles quelles, et la sortie du pull le dit :

| Entrée | Ce qui se passe |
|---|---|
| Non valide | Refusée seule, avec son emplacement et la raison ; l'objet de ce nom reste comme il était, et les autres entrées sont appliquées |
| Deux du même nom | Refusées toutes les deux, en nommant les deux emplacements |
| Nomme un objet qui n'existe pas encore, comme un runner son identifiant | Attend, et est relue au prochain pull de ce type |
| Retirée, alors que quelque chose utilise encore son objet | Refusé : l'objet est conservé jusqu'à ce que plus rien ne l'utilise |
| Renommée dans git | Suivi quand un nom quitte un fichier et qu'un nouveau nom y apparaît, le reste étant inchangé : l'objet garde ses secrets et ce qui l'utilise |
| Déclarée aussi par le [seed de configuration](../seed/) | Non appliquée : l'objet du seed, ou le champ de la page qu'il déclare, reste au seed |

### Activer ou désactiver un usage

Enregistrer un dépôt avec un type activé ou désactivé demande d'abord quoi faire, et montre ce que fera la modification.

| Modification | Question | Ce qu'elle fait |
|---|---|---|
| Activation | **Activer Identifiants** : `Utiliser platform pour Identifiants ?` | Le dépôt est pullé et ses entrées lues ; git l'emporte sur un nom que les deux ont ; les autres objets de l'application sont écrits dans le dépôt, en attente du **Push**, sans leurs secrets |
| Désactivation | **Désactiver Identifiants** : `Ne plus utiliser platform pour Identifiants ?` | Le dépôt est pullé une dernière fois, puis ses objets sont détachés : ils restent dans l'application tels quels, et les fichiers dans git ne sont pas touchés |
| Plusieurs | **Modifier l'usage** : `Modifier ce à quoi sert platform ?` | Une seule question, une section par type, confirmée par **Enregistrer l'usage** |

La question liste aussi ce qui reste dans l'application : les objets du seed de configuration, les runners qui se sont [enregistrés eux-mêmes](../runners/list.html#registration-in-database-mode) en mode base de données, et ceux en attente d'approbation. Un message dit ensuite ce que chaque type a pris, par exemple `Identifiants : 2 lus depuis ses fichiers, 3 écrits dans le dépôt (en attente du Push), 1 remplacés par git, 0 gardés dans cette application.`

### Ce que dit la sortie du pull

**Afficher la sortie du dernier pull** du dépôt contient une ligne par type après la sortie propre de git.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Un objet conservé dans un dépôt affiche **Dépôt : platform** sur sa page (le nom de son dépôt), le fichier de son entrée dans son infobulle. L'enregistrer écrit ce fichier, et le **Push** du dépôt l'envoie à git.

---

## Secrets

Git ne contient jamais un secret en clair : un champ secret d'une entrée n'est qu'une référence `${ENV}`, résolue depuis l'environnement. Les mots de passe, jetons, secrets client et clés s'écrivent `${SEED_RTE_TOKEN}`, comme dans le [seed de configuration](../seed/). Une entrée avec un secret en clair, ou qui nomme une variable non définie, est refusée et nommée dans la sortie du pull ; de même pour une variable du serveur lui-même (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Un secret omis dans une entrée garde celui de la base de données de l'application, et l'application écrit ses propres objets dans git sans leurs secrets.

Un secret saisi dans l'application pour un objet dont l'entrée le donne comme référence `${ENV}` est refusé : changez la variable, ou l'entrée dans git. La façon de définir les variables sur chaque plateforme est décrite dans [Secrets depuis l'environnement](../secrets-from-the-environment.html).

---

## Le concepteur et ces fichiers

Le concepteur ne touche pas aux fichiers que détiennent les types d'usage, si bien que la modification d'un formulaire ne change jamais un paramètre. Il ne liste, ne lit, n'écrit ni ne supprime jamais un fichier qui donne la clé d'un type que son dépôt détient, ni les images qu'un tel fichier nomme. Il refuse aussi d'écrire un fichier dont le contenu donnerait la clé d'un type, et le chargement des formulaires ne lit jamais un tel fichier comme un formulaire.

---

## Chaque type, avec un exemple

Les entrées de chaque type sont au format du seed de configuration, si bien qu'un élément du seed et une entrée de dépôt sont interchangeables. [Chaque type, avec un exemple](config-types.html) montre le YAML de chacun :

- [Catégories, constantes et rôles](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Environnements d'exécution](config-types.html#execution-environments){: #execution-environments}
- [Planifications](config-types.html#schedules){: #schedules}
- [Général](config-types.html#general){: #general}
- [Valeurs par défaut, logo, icône, nom et liens](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Étiquettes et annonces](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Avertissement](config-types.html#disclaimer){: #disclaimer}
- [Utilisateurs et groupes](config-types.html#users-and-groups){: #users-and-groups}
- [Délégations d'approbation](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP et SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Dépôts](config-types.html#repositories){: #repositories}
- [Identifiants, coffres de secrets et bases de données](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registres](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Désactivés](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notifications et syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Assistant de chat et MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
