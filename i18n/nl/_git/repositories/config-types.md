---
layout: default
title: "Elk type, met een voorbeeld"
parent: "Configuratie in git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Elk type, met een voorbeeld
{: .no_toc }

De YAML van elke soort instelling die een repository kan bevatten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat je schrijft onder elke sleutel van [Configuratie in git](config-as-code.html).

De items van elk type hebben het formaat van de config seed, zodat een seed-item en een repository-item uitwisselbaar zijn. De bestandsnamen hieronder zijn voorbeelden: elke naam en elke map zou net zo goed werken.

---

## Categorieën, constanten en rollen

De categorieën en de rollen zijn lijsten, de constanten één map, elk onder een eigen sleutel.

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

Elke rol wordt apart gecontroleerd: een ongeldige wordt apart geweigerd, en de andere worden gebruikt. De rollen kunnen over meerdere bestanden verspreid zijn, en worden gebruikt in de volgorde van hun bestanden. Zie [Rollen](roles.html), [Categorieën](categories.html) en [Constanten](constants.html) voor hun velden.

---

## Uitvoeringsomgevingen

Vanaf 7.9.0 zijn de uitvoeringsomgevingen een lijst `runner_execution_environments:`, in zoveel repositories als de teams willen.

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

De Designer maakt elk ervan in een eigen map. Een naam is uniek over de repositories heen: twee met dezelfde naam worden allebei in een fout genoemd, en geen van beide wordt gebouwd. Zie [De definitie](../rte/designer.html#the-definition) voor elke sleutel.

---

## Planningen

De planners zijn een lijst `controller_schedules:`, waarbij elk item het formulier noemt dat het uitvoert en getimed wordt door precies één van `cron`, `rrule` of `one_time_run`.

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

De jobs die gebruikers met "Later uitvoeren" plannen, blijven in de app. Zie [Timing en einde](../jobs/schedules/timing.html) voor de timings en de prompts.

---

## Algemeen

De instellingen van **Algemeen** zijn één map, op de namen van hun omgevingsvariabelen in kleine letters. Die van de pagina's **Jobs** en **Beveiliging** horen daar ook bij.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Alleen de variabelen die deze pagina's wijzigen, worden overgenomen; een sleutel in hoofdletters, of een variabele die in de echte omgeving is ingesteld, wordt geweigerd. Dat geldt ook voor de variabelen die bepalen wat de server uitvoert, leest of vertrouwt, en die alleen de pagina's wijzigen: die op `*_COMMAND` en `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY`, en `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` en `AZURE_GRAPH_URI` van de Microsoft-aanmelding. Een variabele waarvan de naam eindigt op `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` of `_TOKEN` is alleen een `${ENV}`-verwijzing, naar een variabele met een andere naam: `${METRICS_TOKEN}` zelf is van de server, en wordt geweigerd.

Vanaf 7.14.0 wordt een variabele die de app niet meer leest, zoals `jobs_list_size`, overgeslagen in plaats van geweigerd. De rest van het bestand wordt toegepast, en een regel `Deprecated` van de pull-uitvoer noemt haar (zie [de variabelen die niet meer worden gelezen](../upgrading/#from-713-to-714)).

---

## Standaardwaarden, logo, pictogram, naam en links

De pagina's van Uiterlijk zijn elk één map, met wat de pagina opslaat.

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

Het logo en het pictogram zijn afbeeldingen van de repository, genoemd ten opzichte van het bestand dat ze noemt. Een veld dat de config seed declareert, blijft dat van de seed.

---

## Labels en aankondigingen

De labels en de aankondigingen zijn lijsten van items, elk herkend aan zijn naam.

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

Een aankondiging waarvan het einde al voorbij is, wordt niet geïmporteerd, wat een regel `Not imported` van de pull-uitvoer meldt.

---

## Disclaimer

De disclaimer is een lijst van versies, elk herkend aan zijn `version`, waarvan er hoogstens één ingeschakeld is.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Een gewijzigde tekst uit git corrigeert die versie; `ask_again: true` vraagt iedereen die hem accepteerde opnieuw. Wie wat accepteerde, staat nooit in git.

---

## Gebruikers en groepen

Het item van een groep noemt haar lokale leden; het item van een gebruiker zegt niets over zijn groepen.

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

Het `password` van een lokale gebruiker is alleen een `${ENV}`-verwijzing, gehasht bij het lezen. Een externe gebruiker (`ldap`, `entraid`, `oidc`) geeft alleen zijn `description` en `blocked`. De ingebouwde admin wordt nooit uit git gelezen of naar git geschreven.

Een nieuwe lokale gebruiker heeft een groep nodig: zijn item wordt geweigerd totdat het item van een groep hem in `users` noemt. Het item van een geblokkeerde externe gebruiker verwijderen heft de blokkering op: hij kan zich weer aanmelden, dus houd het item van iemand die vertrekt.

---

## Goedkeuringsdelegaties

Vanaf 7.12.0 zijn de [goedkeuringsdelegaties](../profile/approvals/managing.html) een lijst `controller_approval_delegations:`: de goedkeuringen van een gebruiker gaan van de eerste tot de laatste dag, beide inbegrepen, naar een andere gebruiker, een groep of een rol.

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

`delegate_type` is `user`, `group` of `role`, `user` als het ontbreekt, en zegt wat `delegate_to` noemt.

---

## LDAP en SSO

De LDAP-directories en de SSO-providers zijn lijsten, en elk item noemt de referentie waarmee het zich aanmeldt.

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

Het item met de naam `main` is de hoofddirectory, die nooit hernoemd of verwijderd wordt. `position` bewaart de zoekvolgorde, en `domains` de aanmelddomeinen van de directory.

Een `provider` is er een van drie, en `auto_login: true` op één item slaat er de aanmeldpagina voor over:

| `provider` | Wat het is | Tegelijk ingeschakeld |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | één |
| `oidc` | [OIDC](../authentication/oidc.html) | één |
| `jwt` | [JWT-authenticatie](../authentication/jwt.html), alleen voor de API, vanaf 7.10.0; die heeft geen referentie | meerdere |

---

## Repositories

Een repository kan de andere repositories bevatten, in het formaat van de items `repositories:` van de config seed.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

De repository die ze bevat, staat nooit in haar eigen bestanden, een item zet nooit `use_for_repositories`, en een gebruiker of een token in de `uri` wordt geweigerd: noem in plaats daarvan een referentie. Een verwijderd item verwijdert zijn repository, tenzij die nog niet gepushte wijzigingen heeft. Als geen enkel bestand meer `controller_repositories:` geeft, blijven de repositories in de app, losgekoppeld. Een gebruik dat een andere repository al heeft, wordt geweigerd, en de rest van het item wordt toegepast.

---

## Referenties, secret stores en databases

De referenties worden eerst gelezen, daarna alles wat er een van noemt.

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

Het item van een referentie verwijderen terwijl iets haar nog gebruikt, wordt geweigerd, wat de pull-uitvoer meldt.

---

## Registries

Vanaf 7.9.0 zijn de [registries](../registries.html) een lijst `controller_registries:`, elk met de naam van haar referentie, van het type registry.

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

De `url` van een registry is haar host, met haar poort en pad als die er zijn. Haar `credential` blijft weg voor een publieke registry, en `tls_verify` staat aan tenzij anders gezegd. Een item dat nog door een uitvoeringsomgeving wordt genoemd (`registry: { name: ghcr }`) kan niet worden verwijderd.

---

## Runners

Een runner noemt zijn referentie, van het type van de runner, en wacht zolang ze ontbreekt.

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

Een runner die zichzelf in databasemodus [registreerde](../runners/list.html#registration-in-database-mode), of een die op goedkeuring wacht, blijft in de app.

---

## Uitgeschakeld

Vanaf 7.9.0 zegt het item van een repository, een referentie, een secret store, een database of een registry die uit staat `enabled: false`.

De app schrijft het alleen voor een item dat uit staat, en een item zonder staat aan. Zie [Een repository uitschakelen](adding.html#turning-a-repository-off) en [Een referentie uitschakelen](../credentials.html#turning-a-credential-off).

---

## SSH

De SSH-sleutel van de app en de hosts die ze vertrouwt, zijn één map, gelezen direct na de repositories, voordat die gekloond worden.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` is alleen een `${ENV}`-verwijzing en wordt nooit naar git geschreven: ontbreekt hij, dan houdt de app haar eigen sleutel. `known_hosts` bevat één known_hosts-regel per server, en een lege lijst wist ze.

---

## Meldingen en syslog

De meldingskanalen, de syslogservers en, vanaf 7.13.0, de trace-collectors zijn lijsten van items; een Slack-app, vanaf 7.12.0, noemt een referentie voor elk van haar twee tokens.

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
  - name: dba-slack                    # een Slack-app: goedkeuringen worden in Slack beantwoord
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
controller_tracing:                    # de collectors van Verbindingen > Tracing
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # een referentie van het type tracing
    sample_percent: 50
```

---

## Chat-assistent en MCP

De chatassistent en de MCP-instellingen zijn elk één map.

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

`enable_chat` en de MCP-sleutels zijn namen van omgevingsvariabelen in kleine letters. Een variabele die in de echte omgeving is ingesteld, wordt nooit geschreven, en een map die haar geeft, wordt geweigerd. `api_key` is alleen een `${ENV}`-verwijzing, of ontbreekt. Een bestand dat de provider, het adres of de certificaatcontrole van de chat wijzigt zonder de sleutel of de referentie ervan te geven, wist de opgeslagen, zodat de sleutel nooit naar een andere server gaat.
