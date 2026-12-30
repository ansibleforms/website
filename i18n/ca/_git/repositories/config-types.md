---
layout: default
title: "Tots els tipus, amb un exemple"
parent: "Configuració a git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Tots els tipus, amb un exemple
{: .no_toc }

El YAML de cada mena de configuració que pot contenir un repositori
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què has d'escriure sota cada clau de la [Configuració a git](config-as-code.html).

Les entrades de cada tipus són en el format del config seed, així que un element del seed i una entrada de repositori són intercanviables. Els noms de fitxer de sota són exemples: qualsevol nom i qualsevol carpeta servirien.

---

## Categories, constants i rols

Les categories i els rols són llistes, les constants un mapa, cadascun sota la seva pròpia clau.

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

Cada rol es comprova per separat: un que no és vàlid es rebutja sol, i els altres se serveixen. Els rols es poden repartir en diversos fitxers, i se serveixen en l'ordre dels seus fitxers. Vegeu [Rols](roles.html), [Categories](categories.html) i [Constants](constants.html) per als seus camps.

---

## Entorns d'execució

Des de la 7.9.0 els entorns d'execució són una llista `runner_execution_environments:`, en tants repositoris com vulguin els equips.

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

El Dissenyador crea cadascun en una carpeta pròpia. Un nom és únic entre tots els repositoris: si n'hi ha dos amb el mateix nom, un error els anomena tots dos i no se'n compila cap. Vegeu [La definició](../rte/designer.html#the-definition) per a totes les claus.

---

## Programacions

Les programacions són una llista `controller_schedules:`, cada entrada anomena el formulari que executa i es temporitza amb exactament un de `cron`, `rrule` o `one_time_run`.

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

Les tasques "Executa més tard" que planifiquen els usuaris es queden a l'aplicació. Vegeu [Horari i final](../jobs/schedules/timing.html) per als horaris i les preguntes.

---

## General

Els ajustos de **General** són un mapa, pels seus noms de variable d'entorn en minúscules. Els de les pàgines **Tasques** i **Seguretat** en formen part.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Només s'accepten les variables que canvien aquestes pàgines; es rebutja una clau en majúscules, o una variable definida a l'entorn real. També es rebutgen les variables que decideixen què executa, què llegeix o en què confia el servidor, que només canvien les pàgines: les `*_COMMAND` i `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` i les de l'inici de sessió de Microsoft, `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` i `AZURE_GRAPH_URI`. Una variable el nom de la qual acaba en `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` o `_TOKEN` és només una referència `${ENV}`, a una variable amb un altre nom: `${METRICS_TOKEN}` mateixa és del servidor, i es rebutja.

Des de la 7.14.0 una variable que l'aplicació ja no llegeix, com ara `jobs_list_size`, s'ignora en lloc de rebutjar-se. La resta del fitxer s'aplica, i una línia `Deprecated` de la sortida del pull l'anomena (vegeu [les variables que ja no es llegeixen](../upgrading/#from-713-to-714)).

---

## Valors predeterminats, logotip, icona, nom i enllaços

Les pàgines d'Aparença són un mapa cadascuna, amb el que desa la pàgina.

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
  show_observability: true    # des de la 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true
```

El logotip i la icona són imatges del repositori, indicades respecte al fitxer que les anomena. Un camp que declara el config seed continua sent del seed.

---

## Etiquetes i anuncis

Les etiquetes i els anuncis són llistes d'entrades, cadascuna identificada pel seu nom.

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

Un anunci el final del qual ja ha passat no s'importa, i s'indica en una línia `Not imported` de la sortida del pull.

---

## Avís legal

L'avís legal és una llista de versions, cadascuna identificada per la seva `version`, amb una d'activada com a màxim.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Un text canviat des de git corregeix aquesta versió; `ask_again: true` torna a preguntar a tothom qui l'havia acceptada. Qui ha acceptat què mai no és a git.

---

## Usuaris i grups

L'entrada d'un grup llista els seus membres locals; l'entrada d'un usuari no diu res dels seus grups.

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

La `password` d'un usuari local és només una referència `${ENV}`, amb hash en llegir-la. Un usuari extern (`ldap`, `entraid`, `oidc`) només dona la seva `description` i `blocked`. L'admin integrat mai no es llegeix de git ni s'hi escriu.

Un usuari local nou necessita un grup: la seva entrada es rebutja fins que l'entrada d'un grup l'inclou a `users`. Eliminar l'entrada d'un usuari extern bloquejat aixeca el bloqueig: pot tornar a iniciar sessió, així que conserva l'entrada de qui ha marxat.

---

## Delegacions d'aprovació

Des de la 7.12.0 les [delegacions d'aprovació](../profile/approvals/managing.html) són una llista `controller_approval_delegations:`: les aprovacions d'un usuari passen a un altre usuari, un grup o un rol del primer a l'últim dia, tots dos inclosos.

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

`delegate_type` és `user`, `group` o `role`, `user` si s'omet, i diu què anomena `delegate_to`.

---

## LDAP i SSO

Els directoris LDAP i els proveïdors SSO són llistes, i cadascun anomena la credencial amb què inicia la sessió.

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

L'entrada anomenada `main` és el directori principal, que mai no es canvia de nom ni se suprimeix. `position` manté l'ordre de cerca, i `domains` els dominis d'inici de sessió del directori.

Un `provider` és un de tres, i `auto_login: true` en una entrada omet la pàgina d'inici de sessió per a ella:

| `provider` | Què és | Activats alhora |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | un |
| `oidc` | [OIDC](../authentication/oidc.html) | un |
| `jwt` | [Autenticació JWT](../authentication/jwt.html), només per a l'API, des de la 7.10.0; no té cap credencial | diversos |

---

## Repositoris

Un repositori pot contenir els altres repositoris, en el format dels elements `repositories:` del config seed.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

El repositori que els conté mai no és als seus propis fitxers, una entrada mai no defineix `use_for_repositories`, i un usuari o un token a la `uri` es rebutja: anomena una credencial en lloc seu. Una entrada eliminada suprimeix el seu repositori, tret que tingui canvis que encara no s'han enviat. Quan cap fitxer ja no dona `controller_repositories:`, els repositoris es queden a l'aplicació, desvinculats. Un ús que ja té un altre repositori es rebutja, i la resta de l'entrada s'aplica.

---

## Credencials, magatzems de secrets i bases de dades

Primer es llegeixen les credencials, i després tot el que n'anomena alguna.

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

Eliminar l'entrada d'una credencial mentre alguna cosa encara la fa servir es rebutja, i s'indica a la sortida del pull.

---

## Registres d'imatges

Des de la 7.9.0 els [registres](../registries.html) són una llista `controller_registries:`, cadascun amb la seva credencial, de tipus registre.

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

La `url` d'un registre és el seu host, amb el port i el camí si en té. La seva `credential` s'omet per a un registre públic, i `tls_verify` és activat si no es diu el contrari. Una entrada que un entorn d'execució encara anomena (`registry: { name: ghcr }`) no es pot eliminar.

---

## Runners

Un runner anomena la seva credencial, del tipus del runner, i espera mentre falta.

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

Un runner que [s'ha registrat ell mateix](../runners/list.html#registration-in-database-mode) en mode database, o un que espera aprovació, es queda a l'aplicació.

---

## Desactivats

Des de la 7.9.0 una entrada d'un repositori, una credencial, un magatzem de secrets, una base de dades o un registre que és desactivat diu `enabled: false`.

L'aplicació l'escriu només per a un que és desactivat, i una entrada sense aquesta clau és activada. Vegeu [Desactivar un repositori](adding.html#turning-a-repository-off) i [Desactivar una credencial](../credentials.html#turning-a-credential-off).

---

## SSH

La clau SSH de l'aplicació i els hosts en què confia són un mapa, llegit just després dels repositoris, abans de clonar-los.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` és només una referència `${ENV}`, mai no s'escriu a git: si s'omet, l'aplicació conserva la seva. `known_hosts` conté una línia de known_hosts per servidor, i una llista buida els esborra.

---

## Notificacions i syslog

Els canals de notificació, els servidors syslog i, des de la 7.13.0, els col·lectors de traces són llistes d'entrades; una aplicació de Slack, des de la 7.12.0, anomena una credencial per a cadascun dels seus dos tokens.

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
  - name: dba-slack                    # una aplicació de Slack: les aprovacions es responen a Slack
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
controller_tracing:                    # els col·lectors de Connexions > Traces
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # una credencial de tipus tracing
    sample_percent: 50
```

---

## Assistent de xat i MCP

L'assistent de xat i els ajustos de MCP són un mapa cadascun.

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

`enable_chat` i les claus de MCP són noms de variable d'entorn en minúscules. Una variable definida a l'entorn real mai no s'escriu, i un mapa que la dona es rebutja. `api_key` és només una referència `${ENV}`, o s'omet. Un fitxer que canvia el proveïdor, l'adreça o la comprovació del certificat del xat sense donar-ne la clau o la credencial esborra les desades, de manera que la clau mai no va a un altre servidor.
