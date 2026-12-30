---
layout: default
title: "Esempio"
parent: "Config seed"
nav_order: 1
translated_from: a4bf5174d011d7b9891255957629b25ee40d7a15
---

# Esempio
{: .no_toc }

Un file di seed completo, sezione per sezione
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Il file

Il seguente file di seed dichiara ogni sezione tranne la deprecata `awx`. I segreti arrivano da variabili d'ambiente come `${SEED_AWX_TOKEN}`, e le sezioni usano i loro nomi della 7.8.0 (vedi [Sezioni rinominate](./#renamed-sections)):

```yaml
version: 1

runners:
  items:
    - name: rte01
      type: rte                  # rte (AnsibleForms), awx, semaphore, rundeck or jenkins
      rte_mode: inbound          # an AnsibleForms runner's RTE_MODE: outbound, inbound or database (deprecated, the default)
      credential: rte01          # a credential of the credentials section, of the runner's type
      is_default: true           # playbook forms that name no runner run here
    - name: tower
      type: awx
      credential: tower
      is_default: true           # one default per type
      enabled: true              # false: no job goes to it; left as it is when not declared

secret_stores:
  items:
    - name: vault
      type: vault
      credential: vault-login    # a vault credential of the credentials section: the store's address and token

credentials:
  items:
    - name: vault-login
      credential_type: vault     # how the secret store vault logs in, and where
      url: https://vault.example.com:8200
      password: ${SEED_VAULT_TOKEN}   # the Vault token
    - name: rte01
      credential_type: rte       # an AnsibleForms runner's token, and its address unless it is outbound
      url: http://rte01.example.com:8000
      password: ${SEED_RTE_TOKEN}   # the RTE_TOKEN of that runner
    - name: tower
      credential_type: awx       # also aap, ascender, semaphore, rundeck, jenkins
      url: https://tower.example.com
      password: ${SEED_AWX_TOKEN}
    - name: production-db
      user: svc_forms
      password: ${SEED_DB_PW}
      host: db.example.com
      port: 3306
      db_type: mysql
      credential_type: database
    - name: ontap-rest
      credential_type: userpass   # a user and password for a REST API, the default
      user: svc_forms
      password: ${SEED_ONTAP_PW}
    - name: smtp-login
      credential_type: smtp      # a mail server and its login: host is required
      host: smtp.example.com
      port: 587
      secure: false              # true: Use TLS to the mail server
      user: svc_forms            # leave user and password out for a relay
      password: ${SEED_SMTP_PW}
    - name: m365-mail
      credential_type: entraid   # an app registration, to send through Microsoft 365 (from 7.6.0)
      tenant_id: ${SEED_M365_TENANT}
      user: ${SEED_M365_CLIENT_ID}    # the client ID
      password: ${SEED_M365_SECRET}   # the client secret ; or client_cert and client_key
    - name: slack-bot
      credential_type: api       # un token, come sua password
      password: ${SEED_SLACK_BOT_TOKEN}
    - name: slack-app
      credential_type: api
      password: ${SEED_SLACK_APP_TOKEN}
    - name: ghcr-login
      credential_type: registry  # a container registry's login, without an address (from 7.9.0)
      user: af-bot
      password: ${SEED_GHCR_TOKEN}   # its password or token
    - name: tempo-login
      credential_type: tracing   # a trace collector's token (from 7.13.0)
      password: ${SEED_TEMPO_TOKEN}

registries:                      # from 7.9.0
  items:
    - name: ghcr                 # the name an execution environment's registry gives
      url: ghcr.io/myorg         # its host, with its port and path if any; https only
      credential: ghcr-login     # a credential of type registry; none for a public registry
      tls_verify: true           # false for a self-signed certificate

databases:                       # from 7.5.0
  items:
    - name: production-db        # the name a field's dbConfig gives
      description: The CMDB
      credential: production-db  # a credential of the credentials section, of type database
      enabled: true              # from 7.9.0, false: no form queries it

sso:                             # oauth2 before 7.8.0
  items:
    - name: corp
      provider: entraid          # entraid (Microsoft Entra ID, azuread prima della 7.8.0), oidc o jwt
      tenant_id: ${SEED_ENTRA_TENANT}
      client_id: ${SEED_ENTRA_CLIENT_ID}
      client_secret: ${SEED_ENTRA_SECRET}   # or credential: an entraid credential
      enable: true
      auto_login: false          # true: la pagina di accesso vi passa direttamente, un provider al massimo
    - name: portal               # dalla 7.10.0: chiamate API con un token di questo issuer, nessun pulsante di accesso
      provider: jwt
      issuer: https://keycloak.example.com/realms/example
      audience: ansibleforms-api
      username_claim: preferred_username   # email se omesso
      groups_claim: groups
      enable: true

repositories:
  prune: true
  items:
    - name: forms
      uri: https://git.example.com/forms.git
      branch: main
      path: prod                 # from 7.10.0: the folder read as its root; none: the whole repository
      use_for_forms: true
      use_for_roles: true        # since 7.8.0, with use_for_categories and use_for_constants
      use_for_categories: true   # instead of use_for_config
      use_for_constants: true
      rebase_on_start: true

syslog:                          # syslog_servers before 7.8.0
  items:
    - name: siem
      host: siem.example.com
      port: 6514
      protocol: tls4             # udp4 (default), udp6, tcp4, tcp6, tls4, tls6, unix, unix-connect
      type: "5424"               # BSD (default) or 5424
      receives: audit            # log, audit or both (default)
      enabled: true
    - name: syslog
      host: syslog.example.com
      level: notice              # the lowest level of the server log it gets (info by default)
      receives: log

tracing:                         # from 7.13.0
  items:
    - name: tempo
      url: https://tempo.example.com:4318   # the collector's OTLP/HTTP address
      credential: tempo-login    # a tracing credential ; none for a collector without a token
      service_name: ansibleforms # the name its traces are listed under
      sample_percent: 50         # the share of the jobs it gets, 1 to 100 (100 by default)
      enabled: true

notifications:                   # notification_channels before 7.8.0
  items:
    - name: mail
      type: mail                 # mail, slack, teams, telegram or webhook
      credential: smtp-login     # an smtp credential: the server, port, TLS and login it sends with
      from_address: ansibleforms@example.com
      is_active: true            # the mail channel the application sends its mail with
    - name: relay
      type: mail                 # no credential (from 7.6.0): its own server, sent without a login
      server: relay.example.com
      port: 25
      secure: false
      from_address: ansibleforms@example.com
    - name: m365
      type: mail
      credential: m365-mail      # an entraid credential: mail through Microsoft 365
      send_through: graph        # graph (the default) or smtp
      from_address: noreply@example.com
    - name: ops-slack
      type: slack
      webhook_url: ${SEED_SLACK_WEBHOOK}
    - name: dba-slack            # dalla 7.12.0: un'app Slack, si risponde alle approvazioni in Slack
      type: slack
      delivery: app              # webhook (il valore predefinito) o app
      chat_id: C0123456789       # l'ID del canale
      token_credential: slack-bot       # una credenziale api: il token del bot
      app_token_credential: slack-app   # una credenziale api: il token a livello di app

labels:
  items:
    - name: Production           # the text of a label beside the header's logo, 40 characters at most
      color: red                 # blue, green, amber, orange, red or grey
      enabled: true
      position: 1                # its place among the labels, lowest first

# ldap is a single-row section, so EVERY field must be declared : see "Single-row
# sections are all or nothing" on Managed objects. Empty is a perfectly good value.
ldap:
  server: ldap.example.com
  port: 389
  ignore_certs: false
  enable_tls: false
  cert: ""
  ca_bundle: ""
  bind_user_dn: cn=bind,dc=example,dc=com
  bind_user_pw: ${SEED_LDAP_PW}
  search_base: dc=example,dc=com
  username_attribute: uid
  groups_attribute: memberOf
  enable: true
  groups_search_base: ""
  group_class: ""
  group_member_attribute: ""
  group_member_user_attribute: ""
  mail_attribute: mail
  groupfilter: ""            # optional

settings:
  url: https://forms.example.com   # the only key it needs from 7.6.0

chat_assistant:              # the chat assistant's model provider ; chat before 7.8.0
  provider: anthropic        # see below, or "" (chat off)
  api_key: ${SEED_CHAT_API_KEY}   # or "" with credential: an api credential (since 7.8.0)
  base_url: ""               # empty for the provider default ; azure and custom need one
  model: claude-opus-5-5
  max_turns: 20
  max_tool_rounds: 6
  timeout_seconds: 60
  allow_job_status: true
  # optional - for a proxy or a vendor with its own ways
  auth_type: ""              # "" (provider default) | bearer | api-key | x-api-key | none
  api_version: ""            # e.g. 2024-10-21 for Azure OpenAI
  request_user: ""           # sent as user, e.g. for a proxy that requires one
  ignore_certs: false        # true skips the certificate check (a self-signed proxy) - insecure
  extra_headers:             # a mapping of extra request headers
    X-Org: ops

# since 7.8.0 : made or changed at each apply, never deleted
groups:
  items:
    - name: operators
      description: Run the day-to-day forms
      users:                 # its members : usernames of local users
        - alice

users:
  items:
    - username: alice        # a local user (type: local, the default)
      email: alice@example.com
      password: ${SEED_ALICE_PW}
    - username: jdoe
      type: ldap             # ldap, entraid or oidc : only description and blocked
      blocked: true
      description: Left on 2026-10-31

# since 7.12.0 : made or changed at each apply, never deleted
approval_delegations:
  items:
    - user: ldap/maria       # whose approvals, as <type>/<username>
      delegate_type: user    # user, group or role ; user when left out
      delegate_to: alice     # to whom ; a bare name is a local user
      start: 2026-12-24      # the first and the last day, both included
      end: 2027-01-06
      comment: Christmas holidays

# since 7.8.0 : each declared field read only on its Settings page
defaults:
  default_theme: dark        # system, light or dark
  default_language: fr
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_forms_view: tiles
  default_menu_width: 21      # rem, 16 to 32

logo:
  logo: images/logo.png      # relative to the seed file ; "" restores the bundled one

icon:
  icon: images/icon.svg

name:
  app_name: ACME Automation

links:
  show_observability: true    # from 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true

mcp:                         # environment variable names in lower case
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false

# since 7.8.0 : made or changed at each apply, never read only
announcements:
  items:
    - name: Maintenance
      message: The app is down on Sunday from 8 to 10.
      level: warning           # info, warning or danger
      start_at: 2030-01-06T08:00:00Z
      end_at: 2030-01-06T10:00:00Z

disclaimer:
  items:
    - version: 2
      title: Terms of use
      text: Use this tool for your own team's systems only.
      checkbox_label: I agree
      enabled: true          # the version in force, one at most
      ask_again: true        # a changed text asks everyone who accepted it again

ssh:
  private_key: ${SEED_SSH_PRIVATE_KEY}
  known_hosts:               # one known_hosts line each ; [] clears them
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

Le sezioni qui sotto spiegano le parti che richiedono più di un commento.

---

## Runner

Dalla 7.3.0 un runner accede con una credenziale del suo tipo, che contiene l'indirizzo del suo server in `url`. Un runner con un proprio `token`, o `username` e `password`, funziona ancora: il seed registra un avviso e li trasforma in una credenziale del genere, che prende il nome del runner. Un runner che indica una credenziale `api` o `userpass` funziona ancora anch'esso, con un avviso: dai invece a quella credenziale il tipo del runner. Entrambi sono deprecati dalla 7.3.0 e verranno rimossi nella 8.0.0. Un runner AnsibleForms senza `rte_mode` è in modalità database, deprecata (vedi [Modalità](../rte/modes.html)). Un runner con `enabled: false` non riceve nessun job, nemmeno come predefinito del suo tipo (vedi [Predefinito e Abilitato](../runners/list.html#default-and-enabled)); senza `enabled`, il seed lo lascia com'è.

Un elemento runner accetta queste chiavi oltre a `name`, `type`, `description`, `credential`, `is_default` ed `enabled`:

| Chiave | Cosa imposta |
|---|---|
| `rte_mode` | La modalità di un runner AnsibleForms: `outbound`, `inbound` o `database` (deprecata, la predefinita) |
| `rte_max_jobs` | I **Job simultanei max** di un runner in modalità socket, da `0` a `10000` (`0`: nessun limite) |
| `rte_cache_mb` | La sua **Cache dei file** in MB, da `0` a `1048576` (`0` non ne conserva nessuno) |
| `rte_files` | I suoi **File dei job**: `transfer` o `local` |
| `rte_drain_seconds` | La sua **Attesa allo stop** in secondi, da `0` a `86400` |
| `rte_default_image` | Dalla 7.9.0, l'[immagine predefinita](../runners/runner-page.html#the-settings-tab) di un runner AnsibleForms: quella in cui girano i suoi job quando il loro modulo non ne nomina nessuna |
| `flavour` | Un runner `awx` che è un AAP o un Ascender: `aap` o `ascender`; nessuno per AWX |
| `project` | L'id del progetto di un runner Semaphore, il nome del progetto di un runner Rundeck, la cartella di un runner Jenkins |
| `uri`, `ignore_certs`, `ca_bundle` | L'indirizzo e il TLS propri del runner, di prima della 7.3.0: usati solo finché la sua credenziale non contiene un `url` |

Le quattro impostazioni `rte_*` sono quelle della scheda Impostazioni della pagina del runner (vedi [La scheda Impostazioni](../runners/runner-page.html#the-settings-tab)): vincono sulle stesse variabili impostate sul runner, e un runner in modalità database le ignora. Un valore fuori dal suo intervallo fa fallire la validazione del seed.

Un [runner Node](../rte/run.html) in modalità database può registrarsi da solo prima che il seed venga applicato. Un runner AnsibleForms del seed il cui `uri` è l'indirizzo con cui un runner del genere si è registrato **adotta** quella riga: prende il nome e i campi dichiarati, e il worker non lo rimuove più quando il runner smette di rispondere, invece di avere una seconda voce per lo stesso runner.

Dalla 7.5.0 la sezione `databases` dichiara i [database](../databases.html) che i moduli interrogano. Un elemento ha un `name`, una `credential` di tipo database e una `description` facoltativa; il seed lo applica dopo le credenziali, e rifiuta una credenziale di un altro tipo.

Dalla 7.9.0 la sezione `registries` dichiara i [registri](../registries.html) in cui vengono inviati gli ambienti di esecuzione. Un elemento ha un `name` e un `url`, e una `description`, una `credential` di tipo registry e un `tls_verify` facoltativi (attivo se non indicato); il seed lo applica dopo le credenziali, e rifiuta una credenziale di un altro tipo.

Dalla 7.9.0 un repository, una credenziale, un archivio di segreti, un database e un registro accettano `enabled: false` per essere disattivati: conservati, ma non usati (vedi [Disattivare un repository](../repositories/adding.html#turning-a-repository-off)). Uno nuovo senza `enabled` è attivo.

---

## Archivi di segreti, credenziali e notifiche

Oltre a quelle nel file qui sopra, gli elementi di queste sezioni accettano le chiavi delle loro pagine nell'app:

| Sezione | Chiavi | Cosa impostano |
|---|---|---|
| `secret_stores` | `type` | `vault` (HashiCorp Vault) o `cyberark_ccp` (CyberArk) |
| | `namespace`, `kv_version`, `default_mount` | Il namespace di un Vault, la versione KV (`1` o `2`) e il mount predefinito |
| | `cache_ttl_seconds`, `extra` | Per quanto tempo un segreto resta in cache (60 per impostazione predefinita), e le opzioni aggiuntive dell'archivio, una mappa |
| | `url`, `token`, `app_id`, `client_cert`, `client_key`, `ignore_certs`, `ca_bundle` | L'indirizzo e l'accesso di un archivio che non nomina nessuna `credential` |
| `credentials` | `secret_store`, `secret_ref` | L'[archivio di segreti](../secret-stores/) da cui si leggono utente e password, e il riferimento al suo interno |
| | `tenant_id`, `issuer`, `redirect_uri` | Il tenant di una credenziale `entraid`, l'issuer di una `oidc`, e l'URI di reindirizzamento di entrambe |
| | `client_cert`, `client_key`, `key_passphrase` | Un certificato client e la sua chiave; la chiave privata di una credenziale `ssh` o `signing_key` è la sua `client_key`, con la sua passphrase |
| | `url`, `ignore_certs`, `ca_bundle` | L'indirizzo a cui accede la credenziale di un runner o di un archivio di segreti, e il suo TLS |
| | `token_header` | L'intestazione in cui viene inviato il token di una credenziale `tracing` |
| `notifications` | `chat_id`, `token_credential`, `api_url` | La chat, il token del bot e l'indirizzo della Bot API di un canale `telegram`; anche di un'app Slack |
| | `url`, `method`, `headers`, `payload`, `verify_tls` | L'indirizzo di un canale `webhook`, `POST` o `PUT`, le intestazioni e il corpo (entrambi JSON come testo), e la verifica del certificato |

Un segreto tra queste è un riferimento `${ENV}`, come nel file.

---

## SSO

La sezione `sso` (`oauth2` prima della 7.8.0) dichiara i [provider SSO](../authentication/), ognuno con il suo client: un `client_id` e un `client_secret`, o una `credential` della sezione credentials. Dalla 7.8.0 Microsoft Entra ID è `provider: entraid`, come lo scrivono i repository. `provider: azuread`, il suo nome di prima, viene ancora letto allo stesso modo, deprecato dalla 7.8.0 e rimosso nella 8, con un avviso nel log del server. I tipi di provider sono:

| `provider` | Di cosa ha bisogno | `enable: true` |
|---|---|---|
| `entraid`, `oidc` | Il suo client, come sopra | su uno di ogni tipo al massimo |
| `jwt`, dalla 7.10.0 | Un `issuer` e un `audience`, nessun client: accetta nell'API i token dell'issuer (vedi [Autenticazione JWT](../authentication/jwt.html)) | su quanti ne servono |

`auto_login: true` su un provider salta la pagina di accesso per quel provider.

---

## Repository

Un elemento repository ha un `name`, un `uri`, un `branch` facoltativo (quello predefinito del remoto quando è omesso), una `credential`, `rebase_on_start`, la pianificazione del pull `cron`, e un flag `use_for_*` per ogni tipo di utilizzo: cosa l'app legge da esso. Dalla 7.10.0 un `path` facoltativo legge una cartella del repository come sua radice, per esempio `prod` o `envs/prod`: più istanze condividono allora un repository e un branch, ognuna leggendo la propria cartella. È relativo, senza `..`, `//` né `/` iniziale, e un seed con un altro viene rifiutato. Vedi [Una cartella come radice](../repositories/adding.html#one-folder-as-the-root).

Dalla 7.8.0 ogni tipo di utilizzo ha il suo flag. `use_for_forms`, `use_for_playbooks`, `use_for_workflows` e `use_for_inventories` esistevano già; gli altri sono nuovi:

| Categoria | Flag |
|---|---|
| Designer | `use_for_categories`, `use_for_constants`, `use_for_forms`, `use_for_inventories`, `use_for_playbooks`, `use_for_workflows`, `use_for_rte` (dalla 7.9.0) |
| Job | `use_for_schedules` |
| Sistema | `use_for_general` |
| Aspetto | `use_for_defaults`, `use_for_logo`, `use_for_icon`, `use_for_name`, `use_for_links`, `use_for_labels`, `use_for_announcements` |
| Accesso | `use_for_disclaimer`, `use_for_users`, `use_for_groups`, `use_for_roles`, `use_for_delegations` (dalla 7.12.0), `use_for_ldap`, `use_for_sso` |
| Connessioni | `use_for_repositories`, `use_for_credentials`, `use_for_secret_stores`, `use_for_registries` (dalla 7.9.0), `use_for_databases`, `use_for_runners`, `use_for_ssh`, `use_for_notifications`, `use_for_chat_assistant`, `use_for_mcp`, `use_for_syslog`, `use_for_tracing` (dalla 7.13.0) |

Più repository possono contenere moduli, playbook, workflow, inventari e ambienti di esecuzione. Ogni altro tipo è contenuto da un repository al massimo: un seed che imposta lo stesso di questi flag su due repository viene rifiutato. Cosa ogni tipo tiene in git è descritto in [Repository git](../repositories/).

`use_for_config` è deprecato dalla 7.8.0 e rimosso nella 8. Viene ancora letto, come `use_for_roles`, `use_for_categories` e `use_for_constants`, con un avviso nel log del server. Quando più repository lo dichiarano, quello che ha già quei tre flag li mantiene (altrimenti il primo nel file), e gli altri non ne ricevono nessuno. Dichiara invece i tre flag.

---

## Mail

La mail passa dai canali mail di `notifications:` (vedi [Mail](../notification-channels/mail.html)). Le chiavi `mail_server`, `mail_port`, `mail_secure`, `mail_username`, `mail_password` e `mail_from` sotto `settings:` sono deprecate dalla 7.6.0 e verranno rimosse nella 8.0.0. Funzionano ancora e registrano un avviso una volta: il seed ne fa un canale mail chiamato `default`, con una credenziale smtp `mail-login` quando c'è un `mail_username`, o con il proprio server per un relay. Dichiara invece tu il canale mail e la sua credenziale, come `mail` e `smtp-login` nel file sopra.

---

## Assistente chat

La sezione `chat_assistant` (`chat` prima della 7.8.0) imposta il provider del modello dell'assistente chat. `provider` è uno tra:

* `anthropic`
* `openai`
* `azure`
* `gemini`
* `grok`
* `mistral`
* `deepseek`
* `groq`
* `openrouter`
* `ollama`
* `custom` : qualsiasi altro endpoint compatibile con OpenAI

Come `ldap`, la sezione `chat_assistant` è una riga singola, quindi ogni campo è obbligatorio tranne quelli facoltativi; un campo facoltativo omesso resta invariato.

Dalla 7.8.0 accetta anche `credential`, una credenziale api della sezione credentials la cui password è la chiave, al posto di `api_key` (dichiara allora `api_key: ""`). L'assistente chat richiede anche `ENABLE_CHAT=1`, che il seed non imposta; vedi la pagina [Assistente chat](../chat/).

---

## Utenti e gruppi

Dalla 7.8.0 le sezioni `groups` e `users` dichiarano gruppi e utenti locali. Vengono creati o modificati a ogni applicazione, mai eliminati, e restano modificabili nell'app (vedi [Utenti e gruppi](../users-and-groups.html)). Un elemento gruppo ha un `name`, una `description` facoltativa e i suoi membri in `users`: i nomi utente di utenti locali. L'elemento di un utente non dice nulla dei suoi gruppi, così un gruppo elenca i propri membri in un unico posto. Il seed applica i gruppi prima degli utenti.

Un elemento utente ha uno `username` e un `type`:

| Tipo | Cosa dà il suo elemento |
|---|---|
| `local` (il predefinito) | `email`, `description`, `blocked`, e `password` come riferimento `${ENV}`, come ogni segreto del seed |
| `ldap`, `entraid`, `oidc` | Solo `description` e `blocked`: il resto arriva dalla sua directory a ogni accesso |

Un nuovo utente locale prende i gruppi del seed che lo elencano, quindi dagliene almeno uno. Senza `password` non può accedere finché un admin non ne imposta una nell'app. Un utente esterno (LDAP, Entra ID o OIDC) viene creato prima ancora del suo primo accesso, così chi se n'è andato è bloccato prima di provarci. L'admin integrato non viene mai dichiarato: resta la via per rientrare.

Dalla 7.12.0 la sezione `approval_delegations` affida le approvazioni di un utente a un altro utente, un gruppo o un ruolo da `start` a `end` (vedi [Approvazioni](../profile/approvals/managing.html)). Ogni elemento è trovato dal suo `user` e dal suo `start`, creato o modificato a ogni applicazione e mai eliminato.

---

## Aspetto, MCP e SSH

Dalla 7.8.0 il seed dichiara anche impostazioni di cui l'app ha una sola copia, ogni sezione nel formato della stessa pagina in un repository git.

| Sezione | Pagina | Chiavi |
|---|---|---|
| `defaults` | **Impostazioni > Aspetto > Valori predefiniti** | `default_theme`, `default_theme_color`, `default_forms_view`, `default_timezone`, `default_date_format`, `default_language`, `default_menu_width` |
| `logo`, `icon` | **Impostazioni > Aspetto > Branding**, nelle schede **Logo** e **Icona** | `logo` o `icon`: il percorso di un file immagine, relativo al file di seed; `""` ripristina quello incluso |
| `name` | **Impostazioni > Aspetto > Branding**, nella scheda **Nome** | `app_name` |
| `links` | **Impostazioni > Aspetto > Collegamenti** | `header_links` (ognuno `id`, `label`, `url`, `icon`, `newTab`, `parent`), `show_designer` e, dalla 7.14.0, `show_observability` |
| `mcp` | **Impostazioni > Sistema > MCP** (**Connessioni** fino alla 7.13) | `enable_mcp`, `mcp_read_only`, `mcp_chat_forms_only` |
| `ssh` | **Impostazioni > Sistema > SSH** (**Connessioni** fino alla 7.13) | `private_key` e `known_hosts` |
| `announcements` | **Impostazioni > Aspetto > Annunci** | Elementi con `name`, `message`, `level`, `enabled`, `start_at`, `end_at` |
| `disclaimer` | **Impostazioni > Accesso > Disclaimer** | Elementi con `version`, `title`, `text`, `checkbox_label`, `enabled`, `ask_again` |

Ogni chiave è facoltativa: ciò che una sezione omette resta come l'app lo ha. Il logo e l'icona vengono controllati come un caricamento (un'immagine, al massimo 900 KB per il logo e 256 KB per l'icona).

Le chiavi di `mcp` sono le variabili d'ambiente del [server MCP](../mcp/) in minuscolo. Una variabile che l'ambiente reale imposta mantiene il valore dell'ambiente: il log del server lo dice, e l'avvio prosegue.

`ssh` contiene la chiave privata dell'app, come riferimento `${ENV}` (la sua chiave pubblica viene ricavata da essa), e i server di cui l'app si fida, una riga known_hosts ciascuno (gli host, il tipo di chiave e la chiave). Viene applicata a ogni avvio.

Un annuncio il cui `end_at` è passato viene escluso. Una `version` del disclaimer è un numero, al massimo una è `enabled`, e un testo modificato corregge quella versione; con `ask_again: true` a tutti quelli che l'hanno accettata viene chiesto di nuovo.

Fino a che punto il seed possiede ognuna di queste sezioni è descritto in [Oggetti gestiti](managed-objects.html#settings-the-seed-declares).
