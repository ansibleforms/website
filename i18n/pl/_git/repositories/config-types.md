---
layout: default
title: "Każdy typ z przykładem"
parent: "Konfiguracja w git"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# Każdy typ z przykładem
{: .no_toc }

YAML każdego rodzaju ustawień, które może przechowywać repozytorium
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów: co wpisać pod każdym kluczem [konfiguracji w git](config-as-code.html).

Wpisy każdego typu mają format config seed, więc element seed i wpis repozytorium są wymienne. Poniższe nazwy plików to przykłady: każda nazwa i każdy folder się nadadzą.

---

## Kategorie, stałe i role

Kategorie i role to listy, stałe to jedna mapa, każde pod własnym kluczem.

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

Każda rola jest sprawdzana osobno: niepoprawna jest odrzucana sama, a pozostałe są udostępniane. Role mogą być rozłożone na kilka plików i są udostępniane w kolejności swoich plików. Ich pola opisują strony [Role](roles.html), [Kategorie](categories.html) i [Stałe](constants.html).

---

## Środowiska wykonawcze

Od wersji 7.9.0 środowiska wykonawcze to lista `runner_execution_environments:`, w tylu repozytoriach, ile chcą zespoły.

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

Projektant tworzy każde w osobnym folderze. Nazwa jest unikalna we wszystkich repozytoriach: dwa środowiska o tej samej nazwie są oba wymieniane w błędzie i żadne nie jest budowane. Każdy klucz opisuje [Definicja](../rte/designer.html#the-definition).

---

## Harmonogramy

Harmonogramy to lista `controller_schedules:`, każdy wpis wskazuje uruchamiany formularz, a jego czas określa dokładnie jedno z `cron`, `rrule` lub `one_time_run`.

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

Zadania „Uruchom później” planowane przez użytkowników zostają w aplikacji. Zobacz [Terminy i zakończenie](../jobs/schedules/timing.html), aby poznać terminy i pytania.

---

## Ogólne

Ustawienia **Ogólne** to jedna mapa, według nazw ich zmiennych środowiskowych pisanych małymi literami. Należą do nich także ustawienia stron **Zadania** i **Bezpieczeństwo**.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Przyjmowane są tylko zmienne, które zmieniają te strony; klucz pisany wielkimi literami lub zmienna ustawiona w rzeczywistym środowisku są odrzucane. Tak samo zmienne, które decydują, co serwer uruchamia, odczytuje lub czemu ufa, a które zmieniają tylko strony: `*_COMMAND` i `*_PATH`, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` oraz zmienne logowania Microsoft: `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` i `AZURE_GRAPH_URI`. Zmienna, której nazwa kończy się na `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` lub `_TOKEN`, to tylko odwołanie `${ENV}` do zmiennej o innej nazwie: samo `${METRICS_TOKEN}` należy do serwera i jest odrzucane.

Od wersji 7.14.0 zmienna, której aplikacja już nie odczytuje, np. `jobs_list_size`, jest pomijana zamiast odrzucana. Reszta pliku jest stosowana, a wiersz `Deprecated` w wyniku pull ją wymienia (zobacz [zmienne już nieodczytywane](../upgrading/#from-713-to-714)).

---

## Wartości domyślne, logo, ikona, nazwa i linki

Strony Wyglądu to po jednej mapie, zawierającej to, co dana strona zapisuje.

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

Logo i ikona to obrazy repozytorium, wskazane względem pliku, który je podaje. Pole zadeklarowane przez config seed pozostaje polem seed.

---

## Etykiety i ogłoszenia

Etykiety i ogłoszenia to listy wpisów, każdy rozpoznawany po nazwie.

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

Ogłoszenie, którego koniec już minął, nie jest importowane, o czym mówi wiersz `Not imported` w wyniku pull.

---

## Zastrzeżenie

Zastrzeżenie to lista wersji, każda rozpoznawana po swoim `version`, z najwyżej jedną włączoną.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

Tekst zmieniony w git poprawia tę wersję; `ask_again: true` ponownie pyta wszystkich, którzy ją zaakceptowali. Kto co zaakceptował, nigdy nie trafia do git.

---

## Użytkownicy i grupy

Wpis grupy wymienia jej lokalnych członków; wpis użytkownika nie mówi nic o jego grupach.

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

`password` lokalnego użytkownika to tylko odwołanie `${ENV}`, haszowane przy odczycie. Użytkownik zewnętrzny (`ldap`, `entraid`, `oidc`) podaje tylko swoje `description` i `blocked`. Wbudowany admin nigdy nie jest odczytywany z git ani do niego zapisywany.

Nowy użytkownik lokalny potrzebuje grupy: jego wpis jest odrzucany, dopóki wpis jakiejś grupy nie wymieni go w `users`. Usunięcie wpisu zablokowanego użytkownika zewnętrznego zdejmuje blokadę: może on znowu się logować, więc zachowaj wpis osoby, która odeszła.

---

## Delegacje zatwierdzeń

Od 7.12.0 [delegacje zatwierdzeń](../profile/approvals/managing.html) są listą `controller_approval_delegations:`: zatwierdzenia użytkownika przechodzą na innego użytkownika, grupę lub rolę od pierwszego do ostatniego dnia, oba włącznie.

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

`delegate_type` to `user`, `group` lub `role`, `user`, gdy go brak, i mówi, co nazywa `delegate_to`.

---

## LDAP i SSO

Katalogi LDAP i dostawcy SSO to listy, każdy wskazujący poświadczenie, którym się loguje.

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

Wpis o nazwie `main` to katalog główny, którego nazwa nigdy nie jest zmieniana i który nigdy nie jest usuwany. `position` zachowuje kolejność wyszukiwania, a `domains` domeny logowania katalogu.

`provider` to jeden z trzech, a `auto_login: true` w jednym wpisie pomija dla niego stronę logowania:

| `provider` | Co to jest | Włączone naraz |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | jeden |
| `oidc` | [OIDC](../authentication/oidc.html) | jeden |
| `jwt` | [Uwierzytelnianie JWT](../authentication/jwt.html), tylko dla API, od wersji 7.10.0; nie ma poświadczenia | kilka |

---

## Repozytoria

Repozytorium może zawierać pozostałe repozytoria, w formacie elementów `repositories:` z config seed.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

Repozytorium, które je zawiera, nigdy nie występuje we własnych plikach, wpis nigdy nie ustawia `use_for_repositories`, a użytkownik lub token w `uri` jest odrzucany: wskaż zamiast tego poświadczenie. Usunięty wpis usuwa swoje repozytorium, chyba że ma ono jeszcze niewypchnięte zmiany. Gdy żaden plik nie podaje już `controller_repositories:`, repozytoria zostają w aplikacji, odłączone. Zastosowanie, które ma już inne repozytorium, jest odrzucane, a reszta wpisu stosowana.

---

## Poświadczenia, magazyny sekretów i bazy danych

Najpierw wczytywane są poświadczenia, a potem wszystko, co wskazuje jedno z nich.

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

Usunięcie wpisu poświadczenia, dopóki coś go jeszcze używa, jest odrzucane, o czym mówi wynik pull.

---

## Rejestry

Od wersji 7.9.0 [rejestry](../registries.html) to lista `controller_registries:`, każdy ze swoim poświadczeniem, typu registry.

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

`url` rejestru to jego host, z portem i ścieżką, jeśli są. Jego `credential` pomija się dla rejestru publicznego, a `tls_verify` jest włączone, dopóki nie powiesz inaczej. Wpisu, który wciąż wskazuje środowisko wykonawcze (`registry: { name: ghcr }`), nie można usunąć.

---

## Runnery

Runner wskazuje swoje poświadczenie, typu tego runnera, i czeka, dopóki go brakuje.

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

Runner, który [zarejestrował się sam](../runners/list.html#registration-in-database-mode) w trybie bazy danych, lub runner oczekujący na zatwierdzenie zostaje w aplikacji.

---

## Wyłączone

Od wersji 7.9.0 wpis repozytorium, poświadczenia, magazynu sekretów, bazy danych lub rejestru, który jest wyłączony, mówi `enabled: false`.

Aplikacja zapisuje to tylko dla wyłączonego, a wpis bez tego jest włączony. Zobacz [Wyłączanie repozytorium](adding.html#turning-a-repository-off) i [Wyłączanie poświadczenia](../credentials.html#turning-a-credential-off).

---

## SSH

Klucz SSH aplikacji i hosty, którym ufa, to jedna mapa, wczytywana zaraz po repozytoriach, zanim zostaną sklonowane.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` to tylko odwołanie `${ENV}`, nigdy nie zapisywane w git: gdy jest pominięte, aplikacja zachowuje własny klucz. `known_hosts` zawiera jeden wiersz known_hosts na serwer, a pusta lista je czyści.

---

## Powiadomienia i syslog

Kanały powiadomień, serwery syslog i, od wersji 7.13.0, kolektory śladów to listy wpisów; aplikacja Slack, od wersji 7.12.0, wskazuje poświadczenie dla każdego ze swoich dwóch tokenów.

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
  - name: dba-slack                    # aplikacja Slack: na zatwierdzenia odpowiada się w Slacku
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
controller_tracing:                    # kolektory z Połączenia > Śledzenie
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # poświadczenie typu tracing
    sample_percent: 50
```

---

## Asystent czatu i MCP

Asystent czatu i ustawienia MCP to po jednej mapie.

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

`enable_chat` i klucze MCP to nazwy zmiennych środowiskowych pisane małymi literami. Zmienna ustawiona w rzeczywistym środowisku nigdy nie jest zapisywana, a mapa, która ją podaje, jest odrzucana. `api_key` to tylko odwołanie `${ENV}` lub jest pomijane. Plik, który zmienia dostawcę, adres lub sprawdzanie certyfikatu czatu, nie podając jego klucza ani poświadczenia, czyści te zapisane, więc klucz nigdy nie trafia na inny serwer.
