---
layout: default
title: "Chaque type, avec un exemple"
parent: "Configuration dans git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Chaque type, avec un exemple
{: .no_toc }

Le YAML de chaque sorte de paramètre qu'un dépôt peut contenir
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins : ce qu'il faut écrire sous chaque clé de la [Configuration dans git](config-as-code.html).

Les entrées de chaque type sont au format du seed de configuration, si bien qu'un élément du seed et une entrée de dépôt sont interchangeables. Les noms de fichiers ci-dessous sont des exemples : n'importe quel nom et n'importe quel dossier conviendraient.

---

## Catégories, constantes et rôles

Les catégories et les rôles sont des listes, les constantes une map, chacun sous sa propre clé.

```yaml
# config/categories.yaml
controller_categories:
  - name: Default
    icon: bars
  - name: Storage
    icon: database
# config/constants.yaml
controller_constants:
  mail_domain: example.com
# config/roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
  - name: default
    groups: []
  - name: operators
    groups:
      - local/operators
    options:
      allowJobRelaunch: true
```

Chaque rôle est vérifié séparément : un rôle non valide est refusé seul, et les autres sont servis. Les rôles peuvent être répartis sur plusieurs fichiers, servis dans l'ordre de leurs fichiers. Voir [Rôles](roles.html), [Catégories](categories.html) et [Constantes](constants.html) pour leurs champs.

---

## Environnements d'exécution

Depuis la 7.9.0, les environnements d'exécution sont une liste `runner_execution_environments:`, dans autant de dépôts que le souhaitent les équipes.

```yaml
# rte-netapp/execution_environment.yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    ansible_collections:
      - name: netapp.ontap
    python_packages:
      - netapp-lib
    registry:
      name: ghcr
```

Le concepteur crée chacun d'eux dans son propre dossier. Un nom est unique parmi tous les dépôts : deux du même nom sont tous deux nommés dans une erreur, et aucun n'est construit. Voir [La définition](../rte/designer.html#the-definition) pour toutes les clés.

---

## Planifications

Les planifications sont une liste `controller_schedules:`, chaque entrée nommant le formulaire qu'elle exécute et cadencée par exactement un de `cron`, `rrule` ou `one_time_run`.

```yaml
controller_schedules:
  - name: Nightly cleanup
    form: Cleanup
    rrule: DTSTART;TZID=Europe/Brussels:20261201T020000 RRULE:FREQ=DAILY;INTERVAL=1
    extra_data:
      retention_days: 14
  - name: Workday backup
    form: Backup
    cron: '30 22 * * 1-5'
```

Les jobs « Exécuter plus tard » que planifient les utilisateurs restent dans l'application. Voir [Cadencement et fin](../jobs/schedules/timing.html) pour les cadencements et les invites.

---

## Général

Les paramètres **Général** sont une seule map, selon les noms de leurs variables d'environnement en minuscules. Ceux des pages **Jobs** et **Sécurité** en font partie.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Seules les variables que modifient ces pages sont prises ; une clé en majuscules, ou une variable définie dans l'environnement réel, est refusée. Il en va de même des variables qui décident de ce que le serveur exécute, lit ou juge fiable, que seules les pages modifient : les `*_COMMAND` et `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` et, pour la connexion Microsoft, `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` et `AZURE_GRAPH_URI`. Une variable dont le nom se termine par `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` ou `_TOKEN` n'est qu'une référence `${ENV}`, vers une variable d'un autre nom : `${METRICS_TOKEN}` lui-même appartient au serveur, et il est refusé.

Depuis la 7.14.0, une variable que l'application ne lit plus, comme `jobs_list_size`, est ignorée au lieu d'être refusée. Le reste du fichier est appliqué, et une ligne `Deprecated` de la sortie du pull la nomme (voir [les variables qui ne sont plus lues](../upgrading/#from-713-to-714)).

---

## Valeurs par défaut, logo, icône, nom et liens

Les pages Apparence sont une map chacune, contenant ce que la page enregistre.

```yaml
# branding.yaml, its images in the assets folder beside it
controller_defaults:
  default_theme: dark
  default_theme_color: "#198754"
  default_forms_view: tiles
  default_menu_width: 21
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_language: fr
controller_logo:
  logo: assets/logo.png
controller_icon:
  icon: assets/icon.svg
controller_name:
  app_name: ACME Automation
controller_links:
  show_observability: true    # from 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true
```

Le logo et l'icône sont des images du dépôt, nommées relativement au fichier qui les nomme. Un champ que déclare le seed de configuration reste celui du seed.

---

## Étiquettes et annonces

Les étiquettes et les annonces sont des listes d'entrées, chacune retrouvée par son nom.

```yaml
controller_labels:
  - name: Production
    color: red
    enabled: true
    position: 1
controller_announcements:
  - name: Maintenance
    message: The app is down on Sunday from 8 to 10.
    level: warning
    start_at: 2030-01-06T08:00:00Z
    end_at: 2030-01-06T10:00:00Z
```

Une annonce dont la fin est déjà passée n'est pas importée, ce que signale une ligne `Not imported` de la sortie du pull.

---

## Avertissement

L'avertissement est une liste de versions, chacune retrouvée par sa `version`, une seule au plus étant activée.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Un texte modifié depuis git corrige cette version ; `ask_again: true` redemande à tous ceux qui l'ont acceptée. Qui a accepté quoi n'est jamais dans git.

---

## Utilisateurs et groupes

L'entrée d'un groupe liste ses membres locaux ; l'entrée d'un utilisateur ne dit rien de ses groupes.

```yaml
controller_groups:
  - name: operators
    description: Run the daily forms
    users:
      - alice
      - bob
controller_users:
  - username: alice
    email: alice@example.com
  - username: bob
    email: bob@example.com
    password: ${BOB_PASSWORD}
  - username: jdoe
    type: ldap
    blocked: true
    description: Left on 2026-10-31
```

Le `password` d'un utilisateur local n'est qu'une référence `${ENV}`, hachée à la lecture. Un utilisateur externe (`ldap`, `entraid`, `oidc`) ne donne que sa `description` et `blocked`. L'admin intégré n'est jamais lu depuis git ni écrit dans git.

Un nouvel utilisateur local a besoin d'un groupe : son entrée est refusée tant que l'entrée d'un groupe ne le liste pas dans `users`. Retirer l'entrée d'un utilisateur externe bloqué lève le blocage : il peut de nouveau se connecter, gardez donc l'entrée d'une personne qui est partie.

---

## Délégations d'approbation

Depuis la 7.12.0, les [délégations d'approbation](../profile/approvals/managing.html) sont une liste `controller_approval_delegations:` : les approbations d'un utilisateur vont à un autre utilisateur, un groupe ou un rôle du premier au dernier jour, tous deux inclus.

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` vaut `user`, `group` ou `role`, `user` s'il est omis, et dit ce que `delegate_to` désigne.

---

## LDAP et SSO

Les annuaires LDAP et les fournisseurs SSO sont des listes, chacun nommant l'identifiant avec lequel il se connecte.

```yaml
controller_ldap:
  - name: main
    server: ldap.example.com
    credential: ldap-bind
    position: 1
controller_sso:
  - name: corp
    provider: entraid
    credential: corp-client
    enable: true
  - name: portal
    provider: jwt
    issuer: https://keycloak.example.com/realms/example
    audience: ansibleforms-api
    username_claim: preferred_username
    groups_claim: groups
    enable: true
```

L'entrée nommée `main` est l'annuaire principal, qui n'est jamais renommé ni supprimé. `position` conserve l'ordre de recherche, et `domains` les domaines de connexion de l'annuaire.

Un `provider` est l'un de trois, et `auto_login: true` sur une entrée saute la page de connexion pour elle :

| `provider` | Ce que c'est | Activés à la fois |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | un |
| `oidc` | [OIDC](../authentication/oidc.html) | un |
| `jwt` | [Authentification JWT](../authentication/jwt.html), pour l'API seulement, depuis la 7.10.0 ; il n'a pas d'identifiant | plusieurs |

---

## Dépôts

Un dépôt peut contenir les autres dépôts, au format des éléments `repositories:` du seed de configuration.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

Le dépôt qui les contient n'est jamais dans ses propres fichiers, une entrée ne définit jamais `use_for_repositories`, et un utilisateur ou un jeton dans l'`uri` est refusé : nommez plutôt un identifiant. Une entrée retirée supprime son dépôt, sauf s'il a des modifications non encore poussées. Quand plus aucun fichier ne donne `controller_repositories:`, les dépôts restent dans l'application, déliés. Un usage qu'un autre dépôt détient déjà est refusé, et le reste de l'entrée est appliqué.

---

## Identifiants, coffres de secrets et bases de données

Les identifiants sont lus en premier, puis tout ce qui en nomme un.

```yaml
controller_credentials:
  - name: git-bot
    credential_type: git
    user: bot
    password: ${GIT_BOT_TOKEN}
  - name: cmdb-login
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    user: svc_forms
    password: ${CMDB_PASSWORD}
controller_secret_stores:
  - name: vault
    type: vault
    credential: vault-login
controller_databases:
  - name: cmdb
    description: The CMDB
    credential: cmdb-login
```

Retirer l'entrée d'un identifiant tant que quelque chose l'utilise encore est refusé, ce que signale la sortie du pull.

---

## Registres

Depuis la 7.9.0, les [registres](../registries.html) sont une liste `controller_registries:`, chacun nommant son identifiant, de type registry.

```yaml
controller_registries:
  - name: ghcr
    description: The team's images
    url: ghcr.io/myorg
    credential: ghcr-login
  - name: lab
    url: registry.lab.example.com:5000
    tls_verify: false
```

L'`url` d'un registre est son hôte, avec son port et son chemin s'il y en a. Son `credential` est omis pour un registre public, et `tls_verify` est activé sauf indication contraire. Une entrée que nomme encore un environnement d'exécution (`registry: { name: ghcr }`) ne peut pas être retirée.

---

## Runners

Un runner nomme son identifiant, du type du runner, et attend tant que celui-ci manque.

```yaml
controller_runners:
  - name: rte-main
    type: rte
    rte_mode: outbound
    credential: rte-main
    rte_max_jobs: 4
    is_default: true
    enabled: true
```

Un runner qui s'est [enregistré lui-même](../runners/list.html#registration-in-database-mode) en mode base de données, ou un runner en attente d'approbation, reste dans l'application.

---

## Désactivés

Depuis la 7.9.0, l'entrée d'un dépôt, d'un identifiant, d'un coffre de secrets, d'une base de données ou d'un registre désactivé dit `enabled: false`.

L'application ne l'écrit que pour un objet désactivé, et une entrée sans elle est activée. Voir [Désactiver un dépôt](adding.html#turning-a-repository-off) et [Désactiver un identifiant](../credentials.html#turning-a-credential-off).

---

## SSH

La clé SSH de l'application et les hôtes auxquels elle fait confiance forment une seule map, lue juste après les dépôts, avant leur clonage.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` n'est qu'une référence `${ENV}`, jamais écrite dans git : omise, l'application garde la sienne. `known_hosts` contient une ligne known_hosts par serveur, et une liste vide les efface.

---

## Notifications et syslog

Les canaux de notification, les serveurs syslog et, depuis la 7.13.0, les collecteurs de traces sont des listes d'entrées ; une app Slack, depuis la 7.12.0, nomme un identifiant pour chacun de ses deux jetons.

```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
  - name: dba-slack                    # une app Slack : on répond aux approbations dans Slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
controller_syslog:
  - name: siem
    host: siem.example.com
    port: 6514
    protocol: tls4
    receives: audit
controller_tracing:                    # les collecteurs de Connexions > Traçage
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # un identifiant de type tracing
    sample_percent: 50
```

---

## Assistant de chat et MCP

L'assistant de chat et les paramètres MCP sont une map chacun.

```yaml
controller_chat_assistant:
  enable_chat: true
  provider: openai
  model: gpt-5
  api_key: ${CHAT_API_KEY}
  allow_job_status: false
controller_mcp:
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false
```

`enable_chat` et les clés MCP sont des noms de variables d'environnement en minuscules. Une variable définie dans l'environnement réel n'est jamais écrite, et une map qui la donne est refusée. `api_key` n'est qu'une référence `${ENV}`, ou est omise. Un fichier qui change le fournisseur, l'adresse ou la vérification du certificat du chat sans donner sa clé ni son identifiant efface ceux qui sont stockés, si bien que la clé ne part jamais vers un autre serveur.
