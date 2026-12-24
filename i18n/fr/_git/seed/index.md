---
layout: default
title: "Seed de configuration"
nav_order: 3
has_children: true
has_toc: false
permalink: /seed/
translated_from: 30d1b52308c10d0861bf393b641f0db56a91ef02
---

# Seed de configuration
{: .no_toc }

Déclarez les objets d'administration dans un fichier
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs qui provisionnent depuis git : déclarez les objets d'administration dans un fichier, pour qu'une instance puisse être reconstruite sur une base de données vide.

---

## Ce qu'il couvre

Mettez dans `CONFIG_SEED_PATH` le chemin d'un fichier YAML, et AnsibleForms l'applique au démarrage. Le fichier déclare des objets et des paramètres qui sinon n'existent que dans la base de données :

| Section            | Ce qu'elle déclare                                                                |
|--------------------|-----------------------------------------------------------------------------------|
| `runners`          | Où s'exécutent les jobs : AnsibleForms, AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins  |
| `secret_stores`    | Les coffres de secrets (HashiCorp Vault, ...)                                     |
| `credentials`      | Les identifiants                                                                  |
| `registries`       | Les registres de conteneurs des environnements d'exécution, depuis la 7.9.0      |
| `databases`        | Les bases de données que les formulaires interrogent, chacune avec son identifiant, depuis la 7.5.0 |
| `sso` | Les fournisseurs SSO : Entra ID, OIDC et, depuis la 7.10.0, l'authentification JWT (`oauth2` avant la 7.8.0) |
| `repositories`     | Les dépôts Git, et ce que l'application lit dans chacun                           |
| `syslog`           | Les serveurs syslog qui reçoivent le journal du serveur et les entrées d'audit (`syslog_servers` avant la 7.8.0) |
| `tracing`          | Les collecteurs auxquels la trace OpenTelemetry de chaque job est envoyée, depuis la 7.13.0 |
| `notifications`    | Les serveurs mail, Slack, Teams, Telegram et les webhooks (`notification_channels` avant la 7.8.0) |
| `labels`           | Les étiquettes à côté du logo de l'en-tête, depuis la 7.3.0                        |
| `ldap`             | La configuration LDAP                                                             |
| `settings`         | L'URL publique ; ses clés mail sont obsolètes depuis la 7.6.0, au profit d'un canal mail |
| `chat_assistant`   | Le fournisseur de modèle de l'assistant de chat (`chat` avant la 7.8.0)           |
| `users`            | Les utilisateurs, locaux et d'un annuaire, depuis la 7.8.0                        |
| `groups`           | Les groupes locaux et leurs membres, depuis la 7.8.0                              |
| `approval_delegations` | Qui approuve pour qui pendant son absence, depuis la 7.12.0 |
| `defaults`         | **Paramètres > Apparence > Valeurs par défaut** : thème, langue, fuseau horaire, depuis la 7.8.0 |
| `logo`, `icon`     | Le logo et l'icône du site, des fichiers image à côté du seed, depuis la 7.8.0    |
| `name`             | Le nom de l'application, depuis la 7.8.0                                          |
| `links`            | Les liens de l'en-tête, et si le lien du Designer s'affiche, depuis la 7.8.0      |
| `announcements`    | Les annonces sous l'en-tête, depuis la 7.8.0                                      |
| `disclaimer`       | Les versions de l'avertissement que les utilisateurs acceptent, depuis la 7.8.0   |
| `mcp`              | Les interrupteurs du serveur MCP, depuis la 7.8.0                                 |
| `ssh`              | La clé privée SSH de l'application et ses hôtes connus, depuis la 7.8.0           |
| `awx`              | Obsolète depuis la 7, supprimé dans la 8 : utilisez `runners` avec `type: awx`    |

L'[Exemple](example.html) montre chaque section, et [Objets gérés](managed-objects.html) jusqu'où le seed possède ce que chacune déclare : la plupart des sections mettent leurs objets en lecture seule dans l'application, quelques-unes ne font que les créer ou les modifier.

Un seed écrit avant la 7 continue de fonctionner : chaque élément de sa section `awx` est appliqué comme un runner de type `awx`, et le journal avertit à chaque application. Déplacez ces éléments sous `runners` avec `type: awx` avant de passer à la 8.

Le seed ne contient **pas** les rôles, les catégories ni les constantes : un dépôt les contient sous forme de [configuration en tant que code](../repositories/config-as-code.html), sinon leurs dossiers locaux (`ROLES_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH`). Il ne contient pas non plus les planifications, les paramètres Général ni les environnements d'exécution, que seul un dépôt conserve dans git. Ce dépôt fait partie des objets que déclare le seed, qui ne peut donc pas s'y trouver.

Le premier admin vient toujours de `ADMIN_USERNAME` / `ADMIN_PASSWORD`, et les utilisateurs LDAP ou SSO de leur annuaire à la connexion. Depuis la 7.8.0, les sections `users` et `groups` peuvent ajouter des utilisateurs et des groupes locaux, et bloquer un utilisateur externe avant sa connexion.

---

## Sections renommées

Depuis la 7.8.0, quatre sections portent le nom des clés sous lesquelles un [dépôt git](../repositories/) contient les mêmes objets, sans `controller_` (`sso:` pour `controller_sso:`) :

| Avant la 7.8.0            | Depuis la 7.8.0    |
|---------------------------|--------------------|
| `oauth2:`                 | `sso:`             |
| `syslog_servers:`         | `syslog:`          |
| `notification_channels:`  | `notifications:`   |
| `chat:`                   | `chat_assistant:`  |

Leurs éléments ne changent pas. Les anciens noms sont toujours lus, obsolètes depuis la 7.8.0 et supprimés dans la 8 : chacun appliqué journalise un avertissement dans le journal du serveur, qui indique le nouveau nom. Un seed qui donne une section sous ses deux noms est refusé. Renommez-les dans le fichier avant de passer à la 8.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Exemple](example.html) | Un fichier seed complet, section par section |
| [Objets gérés](managed-objects.html) | Comment le seed possède les objets qu'il liste, et comment il garde les secrets à l'écart |
| [Rechargement et démarrage](reloading.html) | Modifier le fichier sans redémarrage, et ce qui se passe au démarrage |
| [Kubernetes](kubernetes.html) | Provisionner AnsibleForms depuis une ConfigMap et des Secrets |
| [Modification et audit](environment-and-audit.html) | Verrouiller les pages de paramètres, et ce qu'enregistre le journal d'audit |
