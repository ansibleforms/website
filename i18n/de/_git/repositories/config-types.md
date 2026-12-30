---
layout: default
title: "Jeder Typ, mit einem Beispiel"
parent: "Konfiguration in Git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Jeder Typ, mit einem Beispiel
{: .no_toc }

Das YAML jeder Art von Einstellung, die ein Repository enthalten kann
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins: was Sie unter jeden Schlüssel der [Konfiguration in Git](config-as-code.html) schreiben.

Die Einträge jedes Typs haben das Format des Config-Seeds, sodass ein Seed-Element und ein Repository-Eintrag austauschbar sind. Die Dateinamen unten sind Beispiele: Jeder Name und jeder Ordner wäre ebenso möglich.

---

## Kategorien, Konstanten und Rollen

Die Kategorien und die Rollen sind Listen, die Konstanten eine Map, jede unter ihrem eigenen Schlüssel.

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

Jede Rolle wird für sich geprüft: Eine ungültige wird allein abgelehnt, und die anderen werden bereitgestellt. Die Rollen können über mehrere Dateien verteilt sein und werden in der Reihenfolge ihrer Dateien bereitgestellt. Siehe [Rollen](roles.html), [Kategorien](categories.html) und [Konstanten](constants.html) für ihre Felder.

---

## Ausführungsumgebungen

Ab 7.9.0 sind die Ausführungsumgebungen eine Liste `runner_execution_environments:`, in so vielen Repositories, wie die Teams möchten.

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

Der Designer legt jede in einem eigenen Ordner an. Ein Name ist über alle Repositories eindeutig: Haben zwei denselben, nennt ein Fehler beide, und keine wird gebaut. Alle Schlüssel finden Sie unter [Die Definition](../rte/designer.html#the-definition).

---

## Zeitpläne

Die Zeitpläne sind eine Liste `controller_schedules:`, jeder Eintrag nennt das Formular, das er ausführt, und wird durch genau eines von `cron`, `rrule` oder `one_time_run` getaktet.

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

Die Jobs, die Benutzer mit „Später ausführen“ planen, bleiben in der App. Siehe [Zeiten und Ende](../jobs/schedules/timing.html) für die Zeitangaben und die Eingaben.

---

## Allgemein

Die Einstellungen unter **Allgemein** sind eine Map, nach den Namen ihrer Umgebungsvariablen in Kleinbuchstaben. Die der Seiten **Jobs** und **Sicherheit** gehören dazu.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Nur die Variablen, die diese Seiten ändern, werden übernommen; ein Schlüssel in Großbuchstaben oder eine in der echten Umgebung gesetzte Variable wird abgelehnt. Ebenso die Variablen, die entscheiden, was der Server ausführt, liest oder wem er vertraut; sie ändern nur die Seiten: die mit `*_COMMAND` und `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` sowie für die Microsoft-Anmeldung `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` und `AZURE_GRAPH_URI`. Eine Variable, deren Name auf `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` oder `_TOKEN` endet, ist nur ein `${ENV}`-Verweis auf eine Variable mit anderem Namen: `${METRICS_TOKEN}` selbst gehört dem Server und wird abgelehnt.

Ab 7.14.0 wird eine Variable, die die App nicht mehr liest, etwa `jobs_list_size`, übergangen statt abgelehnt. Der Rest der Datei wird angewendet, und eine Zeile `Deprecated` der Pull-Ausgabe nennt sie (siehe [die nicht mehr gelesenen Variablen](../upgrading/#from-713-to-714)).

---

## Standardwerte, Logo, Symbol, Name und Links

Die Seiten des Erscheinungsbilds sind je eine Map, die enthält, was die Seite speichert.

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

Das Logo und das Symbol sind Bilder des Repositorys, relativ zu der Datei benannt, die sie nennt. Ein Feld, das der Config-Seed deklariert, bleibt das des Seeds.

---

## Labels und Ankündigungen

Die Labels und die Ankündigungen sind Listen von Einträgen, jeder an seinem Namen erkannt.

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

Eine Ankündigung, deren Ende bereits vorbei ist, wird nicht importiert, was eine Zeile `Not imported` der Pull-Ausgabe meldet.

---

## Haftungsausschluss

Der Haftungsausschluss ist eine Liste von Versionen, jede an ihrer `version` erkannt, höchstens eine davon aktiviert.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Ein geänderter Text aus Git korrigiert diese Version; `ask_again: true` fragt alle, die sie akzeptiert haben, erneut. Wer was akzeptiert hat, steht nie in git.

---

## Benutzer und Gruppen

Der Eintrag einer Gruppe listet ihre lokalen Mitglieder; der Eintrag eines Benutzers sagt nichts über seine Gruppen.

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

Das `password` eines lokalen Benutzers ist nur ein `${ENV}`-Verweis, beim Lesen gehasht. Ein externer Benutzer (`ldap`, `entraid`, `oidc`) liefert nur seine `description` und `blocked`. Der eingebaute Admin wird weder aus Git gelesen noch nach Git geschrieben.

Ein neuer lokaler Benutzer braucht eine Gruppe: Sein Eintrag wird abgelehnt, bis der Eintrag einer Gruppe ihn in `users` auflistet. Wird der Eintrag eines gesperrten externen Benutzers entfernt, hebt das die Sperre auf: Er kann sich wieder anmelden, behalten Sie also den Eintrag eines ausgeschiedenen Benutzers.

---

## Genehmigungsvertretungen

Ab 7.12.0 sind die [Genehmigungsvertretungen](../profile/approvals/managing.html) eine Liste `controller_approval_delegations:`: Die Genehmigungen eines Benutzers gehen vom ersten bis zum letzten Tag, beide eingeschlossen, an einen anderen Benutzer, eine Gruppe oder eine Rolle.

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

`delegate_type` ist `user`, `group` oder `role`, `user`, wenn es fehlt, und sagt, was `delegate_to` nennt.

---

## LDAP und SSO

Die LDAP-Verzeichnisse und die SSO-Anbieter sind Listen, jeder Eintrag nennt die Anmeldedaten, mit denen er sich anmeldet.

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

Der Eintrag namens `main` ist das Hauptverzeichnis, das nie umbenannt oder gelöscht wird. `position` hält die Suchreihenfolge und `domains` die Anmeldedomänen des Verzeichnisses.

Ein `provider` ist einer von dreien, und `auto_login: true` bei einem Eintrag überspringt für ihn die Anmeldeseite:

| `provider` | Was es ist | Gleichzeitig aktiviert |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | einer |
| `oidc` | [OIDC](../authentication/oidc.html) | einer |
| `jwt` | [JWT-Authentifizierung](../authentication/jwt.html), nur für die API, ab 7.10.0; sie hat keine Anmeldedaten | mehrere |

---

## Repositories

Ein Repository kann die anderen Repositories enthalten, im Format der Elemente `repositories:` des Config-Seeds.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

Das Repository, das sie enthält, steht nie in seinen eigenen Dateien, ein Eintrag setzt nie `use_for_repositories`, und ein Benutzer oder ein Token in der `uri` wird abgelehnt: Nennen Sie stattdessen Anmeldedaten. Ein entfernter Eintrag löscht sein Repository, außer es hat noch nicht gepushte Änderungen. Liefert keine Datei mehr `controller_repositories:`, bleiben die Repositories in der App, nicht mehr verknüpft. Eine Verwendung, die schon ein anderes Repository hat, wird abgelehnt, und der Rest des Eintrags wird angewendet.

---

## Anmeldedaten, Secret Stores und Datenbanken

Die Anmeldedaten werden zuerst gelesen, dann alles, was eine davon nennt.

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

Den Eintrag von Anmeldedaten zu entfernen, die noch etwas verwendet, wird abgelehnt, was die Pull-Ausgabe meldet.

---

## Registries

Ab 7.9.0 sind die [Registries](../registries.html) eine Liste `controller_registries:`, jede nennt ihre Anmeldedaten vom Typ Registry.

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

Die `url` einer Registry ist ihr Host, mit Port und Pfad, falls vorhanden. Ihre `credential` entfällt bei einer öffentlichen Registry, und `tls_verify` ist an, wenn nichts anderes steht. Ein Eintrag, den noch eine Ausführungsumgebung nennt (`registry: { name: ghcr }`), kann nicht entfernt werden.

---

## Runner

Ein Runner nennt seine Anmeldedaten, vom Typ des Runners, und wartet, solange sie fehlen.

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

Ein Runner, der sich im Datenbankmodus [selbst registriert](../runners/list.html#registration-in-database-mode) hat, oder einer, der auf Genehmigung wartet, bleibt in der App.

---

## Ausgeschaltet

Ab 7.9.0 sagt der Eintrag eines Repositorys, von Anmeldedaten, eines Secret Stores, einer Datenbank oder einer Registry, die ausgeschaltet ist, `enabled: false`.

Die App schreibt es nur für einen ausgeschalteten Eintrag, und ein Eintrag ohne es ist an. Siehe [Ein Repository ausschalten](adding.html#turning-a-repository-off) und [Anmeldedaten ausschalten](../credentials.html#turning-a-credential-off).

---

## SSH

Der SSH-Schlüssel der App und die Hosts, denen sie vertraut, sind eine Map, direkt nach den Repositories gelesen, bevor diese geklont werden.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` ist nur ein `${ENV}`-Verweis und wird nie nach Git geschrieben: Wird er weggelassen, behält die App ihren eigenen. `known_hosts` enthält eine known_hosts-Zeile pro Server, und eine leere Liste löscht sie.

---

## Benachrichtigungen und Syslog

Die Benachrichtigungskanäle, die Syslog-Server und, ab 7.13.0, die Trace-Collectors sind Listen von Einträgen; eine Slack-App, ab 7.12.0, nennt für jedes ihrer zwei Token Anmeldedaten.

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
  - name: dba-slack                    # eine Slack-App: Genehmigungen werden in Slack beantwortet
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
controller_tracing:                    # die Collectors von Verbindungen > Tracing
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # Anmeldedaten vom Typ tracing
    sample_percent: 50
```

---

## Chat-Assistent und MCP

Der Chat-Assistent und die MCP-Einstellungen sind je eine Map.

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

`enable_chat` und die MCP-Schlüssel sind Namen von Umgebungsvariablen in Kleinbuchstaben. Eine in der echten Umgebung gesetzte Variable wird nie geschrieben, und eine Map, die sie liefert, wird abgelehnt. `api_key` ist nur ein `${ENV}`-Verweis oder wird weggelassen. Eine Datei, die Anbieter, Adresse oder Zertifikatsprüfung des Chats ändert, ohne seinen Schlüssel oder seine Anmeldedaten anzugeben, löscht die gespeicherten, sodass der Schlüssel nie an einen anderen Server geht.
