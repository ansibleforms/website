---
layout: default
title: "Ogni tipo, con un esempio"
parent: "Configurazione in git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Ogni tipo, con un esempio
{: .no_toc }

Lo YAML di ogni genere di impostazione che un repository può contenere
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin: cosa scrivere sotto ogni chiave della [Configurazione in git](config-as-code.html).

Le voci di ogni tipo sono nel formato del config seed, così un elemento del seed e una voce di repository sono intercambiabili. I nomi di file qui sotto sono esempi: qualsiasi nome e qualsiasi cartella andrebbero bene.

---

## Categorie, costanti e ruoli

Le categorie e i ruoli sono elenchi, le costanti una mappa, ciascuno sotto la propria chiave.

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

Ogni ruolo viene controllato per conto suo: uno non valido viene rifiutato da solo, e gli altri vengono serviti. I ruoli possono essere distribuiti su più file, serviti nell'ordine dei loro file. Vedi [Ruoli](roles.html), [Categorie](categories.html) e [Costanti](constants.html) per i loro campi.

---

## Ambienti di esecuzione

Dalla 7.9.0 gli ambienti di esecuzione sono una lista `runner_execution_environments:`, in tutti i repository che i team desiderano.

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

Il Designer crea ciascuno in una cartella propria. Un nome è unico tra i repository: due con lo stesso nome vengono entrambi indicati in un errore, e nessuno dei due viene costruito. Vedi [La definizione](../rte/designer.html#the-definition) per ogni chiave.

---

## Pianificazioni

Le pianificazioni sono un elenco `controller_schedules:`, ogni voce nomina il modulo che esegue ed è temporizzata da esattamente uno tra `cron`, `rrule` o `one_time_run`.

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

I job "Esegui più tardi" che gli utenti pianificano restano nell'app. Vedi [Orari e fine](../jobs/schedules/timing.html) per le temporizzazioni e le richieste.

---

## Generale

Le impostazioni **Generale** sono una sola mappa, secondo i nomi delle loro variabili d'ambiente in minuscolo. Ne fanno parte anche quelle delle pagine **Job** e **Sicurezza**.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Vengono accettate solo le variabili che queste pagine modificano; una chiave in maiuscolo, o una variabile impostata nell'ambiente reale, viene rifiutata. Lo stesso vale per le variabili che decidono cosa il server esegue, legge o considera attendibile, che solo le pagine modificano: quelle `*_COMMAND` e `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` e quelle dell'accesso Microsoft `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` e `AZURE_GRAPH_URI`. Una variabile il cui nome termina in `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` o `_TOKEN` è solo un riferimento `${ENV}`, a una variabile con un altro nome: `${METRICS_TOKEN}` stessa è del server, e viene rifiutata.

Dalla 7.14.0 una variabile che l'app non legge più, come `jobs_list_size`, viene saltata invece di essere rifiutata. Il resto del file viene applicato, e una riga `Deprecated` dell'output del pull la indica (vedi [le variabili non più lette](../upgrading/#from-713-to-714)).

---

## Valori predefiniti, logo, icona, nome e collegamenti

Le pagine Aspetto sono una mappa ciascuna, con ciò che la pagina salva.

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

Il logo e l'icona sono immagini del repository, indicate in modo relativo al file che le nomina. Un campo che il config seed dichiara resta quello del seed.

---

## Etichette e annunci

Le etichette e gli annunci sono elenchi di voci, ciascuna trovata dal suo nome.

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

Un annuncio la cui fine è già passata non viene importato, come dice una riga `Not imported` dell'output del pull.

---

## Disclaimer

Il disclaimer è un elenco di versioni, ciascuna trovata dalla sua `version`, con al massimo una attiva.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Un testo cambiato da git corregge quella versione; `ask_again: true` lo richiede di nuovo a tutti quelli che l'hanno accettato. Chi ha accettato cosa non è mai in git.

---

## Utenti e gruppi

La voce di un gruppo elenca i suoi membri locali; la voce di un utente non dice nulla dei suoi gruppi.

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

La `password` di un utente locale è solo un riferimento `${ENV}`, sottoposto a hash alla lettura. Un utente esterno (`ldap`, `entraid`, `oidc`) dà solo la sua `description` e `blocked`. L'amministratore integrato non viene mai letto da git né scritto in git.

Un nuovo utente locale ha bisogno di un gruppo: la sua voce viene rifiutata finché la voce di un gruppo non lo elenca in `users`. Rimuovere la voce di un utente esterno bloccato toglie il blocco: può accedere di nuovo, quindi conserva la voce di chi se n'è andato.

---

## Deleghe di approvazione

Dalla 7.12.0 le [deleghe di approvazione](../profile/approvals/managing.html) sono un elenco `controller_approval_delegations:`: le approvazioni di un utente passano a un altro utente, un gruppo o un ruolo dal primo all'ultimo giorno, entrambi inclusi.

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

`delegate_type` è `user`, `group` o `role`, `user` se omesso, e dice cosa indica `delegate_to`.

---

## LDAP e SSO

Le directory LDAP e i provider SSO sono elenchi, ciascuno con il nome della credenziale con cui accede.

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

La voce chiamata `main` è la directory principale, che non viene mai rinominata né eliminata. `position` mantiene l'ordine di ricerca, e `domains` i domini di accesso della directory.

Un `provider` è uno di tre, e `auto_login: true` su una voce salta la pagina di accesso per quella voce:

| `provider` | Cos'è | Abilitati insieme |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | uno |
| `oidc` | [OIDC](../authentication/oidc.html) | uno |
| `jwt` | [Autenticazione JWT](../authentication/jwt.html), solo per l'API, dalla 7.10.0; non ha credenziale | più di uno |

---

## Repository

Un repository può contenere gli altri repository, nel formato degli elementi `repositories:` del config seed.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

Il repository che li contiene non è mai nei propri file, una voce non imposta mai `use_for_repositories`, e un utente o un token nell'`uri` viene rifiutato: indica invece una credenziale. Una voce rimossa elimina il suo repository, a meno che abbia modifiche non ancora inviate. Quando nessun file dà più `controller_repositories:`, i repository restano nell'app, scollegati. Un utilizzo che un altro repository ha già viene rifiutato, e il resto della voce applicato.

---

## Credenziali, archivi di segreti e database

Le credenziali vengono lette per prime, poi tutto ciò che ne nomina una.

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

Rimuovere la voce di una credenziale mentre qualcosa la usa ancora viene rifiutato, come dice l'output del pull.

---

## Registri

Dalla 7.9.0 i [registri](../registries.html) sono una lista `controller_registries:`, ognuno con la sua credenziale, di tipo registry.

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

L'`url` di un registro è il suo host, con la porta e il percorso se ci sono. La sua `credential` si omette per un registro pubblico, e `tls_verify` è attivo se non indicato. Una voce ancora nominata da un ambiente di esecuzione (`registry: { name: ghcr }`) non si può rimuovere.

---

## Runner

Un runner nomina la sua credenziale, del tipo del runner, e attende finché manca.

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

Un runner che si è [registrato da solo](../runners/list.html#registration-in-database-mode) in modalità database, o uno in attesa di approvazione, resta nell'app.

---

## Disattivato

Dalla 7.9.0 la voce di un repository, una credenziale, un archivio di segreti, un database o un registro disattivato dice `enabled: false`.

L'app la scrive solo per uno disattivato, e una voce senza di essa è attiva. Vedi [Disattivare un repository](adding.html#turning-a-repository-off) e [Disattivare una credenziale](../credentials.html#turning-a-credential-off).

---

## SSH

La chiave SSH dell'app e gli host di cui si fida sono una sola mappa, letta subito dopo i repository, prima che vengano clonati.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` è solo un riferimento `${ENV}`, mai scritto in git: se omessa, l'app mantiene la propria. `known_hosts` contiene una riga known_hosts per server, e un elenco vuoto li cancella.

---

## Notifiche e syslog

I canali di notifica, i server syslog e, dalla 7.13.0, i collettori di tracce sono liste di voci; un'app Slack, dalla 7.12.0, nomina una credenziale per ciascuno dei suoi due token.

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
  - name: dba-slack                    # un'app Slack: si risponde alle approvazioni in Slack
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
controller_tracing:                    # i collettori di Connessioni > Tracciamento
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # una credenziale di tipo tracing
    sample_percent: 50
```

---

## Assistente chat e MCP

L'assistente chat e le impostazioni MCP sono una mappa ciascuno.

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

`enable_chat` e le chiavi MCP sono nomi di variabili d'ambiente in minuscolo. Una variabile impostata nell'ambiente reale non viene mai scritta, e una mappa che la dà viene rifiutata. `api_key` è solo un riferimento `${ENV}`, oppure viene omessa. Un file che cambia il fornitore, l'indirizzo o la verifica del certificato della chat senza dare la sua chiave o credenziale cancella quelle salvate, così la chiave non va mai a un altro server.
