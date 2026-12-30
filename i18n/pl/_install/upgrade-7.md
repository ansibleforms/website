---
layout: default
title: "Aktualizacja do v7"
parent: "Aktualizacja"
nav_order: 1
translated_from: 22993d635f42618e03590ff445765080d9769842
---

# Aktualizacja do v7
{: .no_toc }

Co zmienić, będąc jeszcze na 6.5, i co się zmienia po przejściu na wersję 7
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Wersja 7 usuwa wszystko, co w 6.x było oznaczone jako przestarzałe; najpierw popraw to na 6.5, gdzie działa zarówno stare, jak i nowe, a dopiero potem aktualizuj.

---

## Przed aktualizacją (na 6.5)

### Formularze we własnych plikach

Formularze znajdują się tylko w folderze formularzy (`FORMS_FOLDER_PATH`) lub w repozytorium formularzy. Kategorie, role i stałe były przed wersją 7.11.0 w `config.yaml`; od tej wersji są we własnych plikach, a pierwszy start je tam przenosi (zobacz [Przestarzałe w 7](#deprecated-in-7-removed-in-8)).

- **Plik `forms.yaml`:** zmień jego nazwę na `config.yaml`. Na 6.5 strona ustawień ma do tego przycisk **Convert forms.yaml to config.yaml**.
- **Sekcja `forms:` w konfiguracji bazowej:** wersja 7 ją odrzuca. Przenieś każdy formularz do osobnego pliku, na przykład przeciągając go do pliku w projektancie 6.5.
- **Zmienne środowiskowe:**

  | Usunięte | Zamiast tego użyj |
  |---|---|
  | `FORMS_PATH` | `CONFIG_PATH` i `FORMS_FOLDER_PATH` |
  | `ENABLE_FORMS_YAML_IN_DATABASE` | `ENABLE_CONFIG_IN_DATABASE` |

### Pole `table`

Wersja 7 odrzuca pola `table`, a razem z nimi ich właściwości (`tableFields`, `insertColumns`, `readonlyColumns`, `tableTitleAdd`, `tableTitleEdit`): użyj pola `list` z `subform` i zamień `from` każdej kolumny na wyrażenie na `__parent__` (zobacz [FAQ](faq#how-do-i-migrate-from-table--tablefields-to-list--subform)).

Od wersji 7.6.0 pole `list` znowu przyjmuje `readonlyColumns`, dla wierszy, które już zawiera (zobacz [List](formfields/list.html)).

### Zmienione nazwy właściwości

Każda usunięta właściwość ma bezpośredni zamiennik:

| Usunięte | Zamiast tego użyj |
|---|---|
| `disableRelaunch: true` (formularz) | `allowRelaunch: false` |
| `noOutput: true` (pole) | `output: false` |
| `enableLogin` (opcja roli) | `allowLogin` |

### Źródła danych i schematy danych

Importy źródeł danych i ich strony administracyjne zostały usunięte, podobnie jak kolekcja Galaxy AnsibleForms, której moduły służyły tylko im.

- Zaplanowane importy przestają działać, a tabele źródeł danych są usuwane: najpierw zanotuj to, czego potrzebujesz.
- Schematy danych wypełniane przez import są osobnymi bazami danych i pozostają. Formularz, który odpytuje je przez poświadczenie, nadal działa.
- Aby te dane były aktualne, uruchamiaj import jako własny playbook, na przykład z harmonogramu.

### API v1

`/api/v1/*` zostało usunięte; używaj `/api/v2/*` (interaktywna dokumentacja pod `/api/v2/docs`). Wywołania, których skrypty zwykle używają, to:

| v1 | v2 |
|---|---|
| `POST /api/v1/auth/login` | `POST /api/v2/auth/login` |
| `POST /api/v1/token` | `POST /api/v2/token` |
| `POST /api/v1/job` | `POST /api/v2/job` |

v2 odpowiada kodami stanu HTTP (`400`, `403`, `404`, `422`) i zwykłą treścią JSON, a nie kopertą `{ status, message, data }` z v1.

**Dotyczy to też callbacków jednokrotnego logowania.** Adres przekierowania z `/api/v1/` już nie odpowiada: logowanie wraca na stronę logowania, nie logując użytkownika. Zmień go na `/api/v2/` w dwóch miejscach, u dostawcy SSO w AnsibleForms i u dostawcy tożsamości (adresy przekierowania w rejestracji aplikacji Entra ID, prawidłowe adresy przekierowania klienta OIDC):

- Entra ID: `https://<your host>/api/v2/auth/azureadoauth2/callback` lub od wersji 7.3.0 `/api/v2/auth/entraid/callback`
- OIDC: `https://<your host>/api/v2/auth/oidc/callback`

---

## Co się zmienia w 7

Wersja 7 zmienia sposób uruchamiania playbooków i zaostrza kilka ustawień domyślnych. Sprawdź każdy z poniższych punktów przy przejściu z 6.5 oraz to, co [7.14.0 zmienia w ustawieniach](upgrading/index.html#from-713-to-714), np. cztery zmienne, które nie są już odczytywane.

### Playbooki działają na runnerze

Wersja 7 nie uruchamia już `ansible-playbook` w kontenerze AnsibleForms, a obraz aplikacji nie zawiera już ansible ani pythona. Zadanie formularza z playbookiem trafia do [runnera](runners.html) typu AnsibleForms, który uruchamia je w środowisku wykonawczym, obrazie z pythonem, ansible-core i kolekcjami (zobacz [Jak przebiega zadanie](run/)). Sposób instalacji AnsibleForms decyduje, który runner działa obok aplikacji:

| Jak uruchamiasz AnsibleForms | Jego runner |
|---|---|
| [Docker Compose](installation/docker-compose.html) | Usługa `rte`, [runner AnsibleForms](rte/runner/): każde zadanie we własnym kontenerze, przez gniazdo silnika |
| [Chart Helm](installation/kubernetes.html) | Kontener `rte` poda serwera, domyślnie runner AnsibleForms: każde zadanie we własnym podzie |
| [Docker](installation/docker.html) | Kontener `rte`, runner AnsibleForms, tak jak w Docker Compose |
| [Ze źródeł](installation/from-source.html), [bez kontenerów](installation/native.html) | [Runner Node](rte/run.html), przestarzały: kontroler z `AF_ROLE=rte`, każdy playbook jako jego proces potomny |

Od wersji 7.3.0 aplikacja łączy się z runnerem i utrzymuje otwarty jeden WebSocket (zobacz [Tryby](rte/modes.html)): runner nie dostaje ustawień bazy danych ani `ENCRYPTION_SECRET`. Jego ustawienia:

| Ustawienie | Wartość |
|---|---|
| `RTE_MODE` | `inbound`: aplikacja łączy się z runnerem. Runner w innej sieci używa `outbound` (zobacz [Tryby](rte/modes.html)). |
| `RTE_TOKEN` | Token o długości co najmniej 16 znaków. Aplikacja loguje się nim do gniazda runnera, a runner bez niego nie uruchomi się. |
| `RTE_FILES` | `local`, gdy runner montuje ten sam folder trwały co aplikacja, tak jak obok niej, aby znajdował playbooki i repozytoria. |
| `AF_ROLE` | Tylko runner Node: `rte`. Obrazy środowiska wykonawczego już to ustawiają. |

Następnie daj zadaniom to, co kontener aplikacji 6.5 montował dla ansible: `ansible.cfg` w `/etc/ansible/ansible.cfg`, twoje role w `/etc/ansible/roles`, twoje kolekcje w `/etc/ansible/collections` i folder ssh w `/home/node/.ssh`:

- **Runner AnsibleForms** : wymień je w [`RTE_JOB_MOUNTS`](rte/runner/docker.html#host-folders-in-the-jobs), jak robi to projekt Docker Compose
- **Runner chartu Helm** : wymień je w `containers.rte.podPerJob.mounts`
- **Runner Node** : zamontuj je w jego własnym kontenerze, w którym działają jego playbooki

Następnie zadeklaruj runner, w [config seed](seed/) tak jak robią to projekt Docker Compose i chart Helm, albo w **Połączenia → Runnery**: poświadczenie AnsibleForms z adresem runnera (na przykład `http://rte:8000`) i tym samym tokenem oraz runner typu AnsibleForms, w trybie przychodzącym, który je wskazuje:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
```

Seed odczytuje `RTE_TOKEN` ze środowiska aplikacji. Zobacz [runnery](runners.html) i [Runner AnsibleForms](rte/runner/).

{: .warning }
> **Ten sam kontrakt dla aplikacji i runnera** Aplikacja rozwiązuje poświadczenia zadania i przekazuje je do runnera zaszyfrowane dla tego runnera, a oba muszą mówić tym samym kontraktem: 3 od wersji 7.3.0, w trybach gniazda. Runner z innym kontraktem jest odrzucany: utrzymuj runner na wydaniu aplikacji i aktualizuj oba razem. Runner ze starszego wydania 7 nadal działa, dopóki kontrakt pozostaje ten sam (zobacz [Kontrakt](rte/images.html#the-contract)).


### Co zawiera obraz EE

Obrazy środowiska wykonawczego występują w trzech warstwach, każda zbudowana na poprzedniej: runner AnsibleForms uruchamia każde zadanie w jednej z nich (`RTE_IMAGE`), a runner Node sam działa w jednej z nich. Wybierz tę, która pasuje do twoich playbooków:

| Obraz | Zawartość |
|---|---|
| `ansibleforms-rte-full` | Domyślny w projekcie Docker Compose i charcie Helm. Ansible 15 z ansible-core 2.22 (Ansible 14 przed wersją 7.8.0) oraz kolekcje i biblioteki pythona, które miał obraz 6.5. |
| `ansibleforms-rte-core` | Python 3.15 (3.14 przed wersją 7.13.0), ansible-core i kilka popularnych bibliotek, bez kolekcji. Dodaj własne w obrazie zbudowanym na jego bazie. |
| `ansibleforms-rte-base` | Tylko Node.js i serwer AnsibleForms (runner Node), bez pythona i ansible, do zbudowania obrazu z własnymi wersjami. |

Przejście z 6.5 (ansible 12 z ansible-core 2.19) zmienia też te rzeczy dla Twoich playbooków:

- **ansible-core 2.22:** przeczytaj [porting guides](https://docs.ansible.com/ansible/latest/porting_guides/porting_guides.html) dla 2.20, 2.21 i 2.22.
- **Python 3.15:** obrazy środowiska wykonawczego działają na pythonie 3.15 od wersji 7.13.0, a wcześniej na 3.14.
- **Koniec z `boto`:** stara biblioteka `boto` 2 zniknęła. Kolekcja `amazon.aws` używa `boto3`, która jest dołączona.

Dwie zmienne środowiskowe należą teraz do runnera, więc ustaw je tam:

| Zmienna | Zmiana |
|---|---|
| `ANSIBLE_PATH` | Folder playbooków, na runnerze. Odczytuje go też aplikacja, dla playbooków pokazywanych w Projektancie i tych, które wysyła do runnera z `RTE_FILES=transfer`: jeśli go zmieniasz, ustaw go w obu miejscach. |
| `PROCESS_MAX_BUFFER` | Teraz domyślnie 50 MB. Po jego przekroczeniu wynik zadania nie jest już zapisywany (zadanie o tym informuje), ale playbook działa dalej, zamiast zostać zatrzymany. |


### Kontenery działają jako uid 1000

Obrazy aplikacji i RTE działają jako użytkownik `node` (uid 1000) zamiast roota, a ich folder domowy to `/home/node`:

- **Przekaż wolumeny uid 1000, jednorazowo.** Dla wolumenów persistent i ssh uruchom `docker run --rm -v <volume>:/v alpine chown -R 1000:1000 /v`; dla folderu hosta `sudo chown -R 1000:1000 <folder>`. Na Kubernetes ustaw `fsGroup: 1000`.
- **Montuj folder ssh w `/home/node/.ssh`**, a nie w `/root/.ssh`. Jeśli ustawiłeś [`HOME_PATH`](customization/paths.html#env_HOME_PATH) na `/root`, usuń to ustawienie lub ustaw je na `/home/node`.
- **Własny obraz EE** zbudowany na jednej z warstw obrazów przełącza się na `USER root` na czas instalacji i z powrotem na `USER node` na końcu.


### Weryfikacja uruchomienia jest włączona

[`LAUNCH_VALIDATION`](customization/features.html#env_LAUNCH_VALIDATION) ma teraz domyślnie wartość `enforce` (6.5: `off`). Każde uruchomienie, z przeglądarki lub z `POST /api/v2/job`, jest sprawdzane pod kątem reguł formularza, a zadanie używa extravars i poświadczeń, które serwer buduje ze sprawdzonych wartości.

- **Wywołujący REST muszą wysyłać `rawFormData`**, surowe wartości pól w takiej postaci, w jakiej wysyła je przeglądarka. Uruchomienie z samym `extravars` jest odrzucane, bo nie da się sprawdzić jego wartości.
- **Aby najpierw zobaczyć, co zostałoby odrzucone**, ustaw `LAUNCH_VALIDATION=log` i przeczytaj ostrzeżenia w dzienniku. `off` przywraca zachowanie z 6.5.

Szczegóły opisuje strona [Weryfikacja uruchomienia](launch-validation/).


### Playbooki nie widzą już ustawień aplikacji

Playbook nie dziedziczy już zmiennych środowiskowych, które odczytuje samo AnsibleForms: `ENCRYPTION_SECRET`, ustawień `DB_*`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, ustawień `VAULT_*`, wszystkich innych udokumentowanych zmiennych i wszystkich zmiennych `MYSQL_*`. Na runnerze Node reszta jego środowiska, na przykład `PATH`, proxy, ustawienia `ANSIBLE_*` i poświadczenia chmurowe, jest przekazywana jak dotąd. Na runnerze AnsibleForms kontener zadania ma środowisko swojego obrazu, a z własnego środowiska runnera tylko `PYTHONPATH` i `TZ`: pozostałe ustaw w obrazie.

Playbook, który odczytywał jedną z nich przez `lookup('env', ...)`, musi uzyskać wartość w inny sposób: przekaż ją jako extravar lub poświadczenie albo ustaw ją pod inną nazwą w obrazie lub na runnerze Node.

### Tylko rola admin zarządza runnerami i administratorami

Użytkownik z dostępem do ustawień nie ma już pełnej kontroli nad tym, kto jest administratorem i dokąd trafiają poświadczenia:

- **Runnery:** tylko rola admin dodaje, zmienia lub usuwa runner, ponieważ runner otrzymuje poświadczenia zadań, które uruchamia. Użytkownicy z dostępem do ustawień nadal mogą przeglądać i testować runnery.
- **Konta i grupy administratorów:** tylko rola admin nadaje uprawnienia administratora. Bez niej użytkownik nie może dodać konta do grupy, którą wymienia rola admin, ani zmienić, zresetować lub usunąć konta administratora lub takiej grupy.
- **Role:** projektant bez roli admin nie może zmieniać ról. Zapis lub przywrócenie, w którym role się różnią, jest odrzucane.

Nadaj rolę admin temu, kto zarządza runnerami, administratorami i rolami.

### Domyślne hasło trzeba zmienić

Użytkownik, który loguje się publicznym hasłem domyślnym `AnsibleForms!123`, musi je najpierw zmienić. Do tego czasu każde inne wywołanie API odpowiada `403` z kodem `password_change_required`, a przeglądarka pokazuje stronę zmiany hasła.

Zaloguj się raz i wybierz nowe hasło albo ustaw [`ADMIN_PASSWORD`](customization/server.html#env_ADMIN_PASSWORD) przed pierwszym uruchomieniem. Skrypty logujące się hasłem domyślnym muszą używać innego.

### Tokeny wygasają przy wylogowaniu i zmianie hasła

Wylogowanie kończy teraz tokeny tej sesji, a zmiana hasła kończy wszystkie sesje tego użytkownika, więc po zmianie hasła zaloguj się ponownie.

Token API zażądany z `?expiryDays=` żyje najwyżej [`API_TOKEN_MAX_DAYS`](customization/security.html#env_API_TOKEN_MAX_DAYS) dni (domyślnie 90). Skrypty używające długoterminowych tokenów API muszą zażądać nowego, zanim stary wygaśnie.

### Entra ID wymaga twojego tenanta

Logowanie przez Entra ID (Azure AD) używa teraz OpenID Connect wyłącznie z Twoim własnym tenantem, a użytkownik innego tenanta nie może się zalogować. Dostawca bez identyfikatora tenanta albo z `common`, `organizations` lub `consumers` jest odrzucany.

- **Ustaw identyfikator tenanta** u dostawcy SSO: Directory (tenant) ID, czyli GUID, lub domenę tenanta.
- **Nadaj uprawnienia Graph:** logowanie prosi o `openid profile email User.Read GroupMember.Read.All`. Nadaj rejestracji aplikacji delegowane uprawnienia Microsoft Graph `User.Read` i `GroupMember.Read.All`, ze zgodą administratora.
- **W rolach preferuj identyfikatory grup:** wskazuj grupę jako `azuread/<object id>` (od wersji 7.3.0 `entraid/<object id>`), a nie przez jej nazwę wyświetlaną.

Konfigurację opisuje strona [Entra ID](authentication/entra-id.html).

### Hasła mają minimalną długość

Lokalne hasło ustawiane przez aplikację wymaga co najmniej [`PASSWORD_MIN_LENGTH`](customization/security.html#env_PASSWORD_MIN_LENGTH) znaków (domyślnie 8) i nie może być nazwą użytkownika ani hasłem domyślnym. `PASSWORD_MIN_LENGTH=0` wyłącza sprawdzanie długości. Istniejące hasła nadal działają.

### Uruchamiaj kontenery z polityką restartu

Nieprzechwycony wyjątek kończy teraz proces, zapisany w dzienniku na poziomie `crit`, zamiast pozostawiać go działającego w nieznanym stanie. Uruchamiaj kontenery z polityką restartu, na przykład `--restart unless-stopped` w Dockerze (projekt docker-compose ją ustawia). Kubernetes sam restartuje pody.

### Połączenia AWX i link strony głównej

W 7 zniknęły jeszcze dwie rzeczy, bez konieczności robienia czegokolwiek na 6.5:

- **Połączenia AWX i AAP:** tabela `awx`, `/api/v2/awx` i strona A.A.P. zniknęły. Aktualizacja przenosi każde połączenie AWX lub AAP do **Połączenia → Runnery**, jako runner typu `awx`, a formularze z `awx:` nadal działają.
- **`NAV_HOME_LABEL` i `NAV_HOME_ICON`:** nie są już odczytywane. Pierwszy link w nagłówku to zawsze Formularze.

### Wyrażenia po stronie serwera przyjmują mniej

Od wersji 7.13.0 AnsibleForms sprawdza składnię wyrażenia wykonywanego na serwerze i odrzuca kilka rzeczy, które wcześniej przepuszczał:

- **Ciało funkcji w nawiasach klamrowych**, na przykład `x => { return x.name }`: napisz `x => x.name`, a dla obiektu `x => ({ n: x.name })`.
- **Przypisania i `this`**, na przykład `x => x.a = 1`: zwróć nowy obiekt, `x => ({ ...x, a: 1 })`.
- **Nazwa właściwości wyliczana przez wyrażenie**, na przykład `x[y.key]`: wpisz nazwę wprost, `x.name` lub `x['name']`.
- **`call`, `apply` i `bind`** na funkcji.

Błąd takiego pola zawiera `is not allowed in a server expression`. Wyrażenie, które tego potrzebuje, może działać w przeglądarce z [`runLocal: true`](expressions/local.html) albo stać się [twoją własną funkcją](expressions/remote.html#your-own-functions).

### Przestarzałe w 7, usunięte w 8

Te elementy nadal działają w 7, ale każdy zapisuje ostrzeżenie w dzienniku, gdy jest używany. Przejdź na zamiennik przed wersją 8:

| Przestarzałe | Zamiast tego użyj |
|---|---|
| Zmienne środowiskowe `VAULT_*` | Magazyn sekretów o nazwie `vault` (**Połączenia → Magazyny sekretów**). Pierwsze uruchomienie 7 importuje zmienne raz jako ten magazyn, a potem je ignoruje. |
| Zmienne środowiskowe `LOG_SYSLOG_*` | Serwer syslog (**Połączenia → Syslog**). Gdy ustawione jest `LOG_SYSLOG_HOST`, pierwsze uruchomienie 7 importuje je raz jako serwer `syslog`, który otrzymuje dziennik serwera jak dotąd, a potem je ignoruje. Aby wysyłać też wpisy audytu, ustaw go tak, aby odbierał oba. |
| `vault_path` w poświadczeniu (API, config seed) | `secret_store` i `secret_ref`. Zobacz [Magazyny sekretów](secret-stores/). |
| Rola `public` w konfiguracji bazowej | Rola `default`. Nazwa w pliku jest zmieniana przy wczytywaniu konfiguracji; w szablonie ytt zmień ją ręcznie. `public` w `roles:` formularza nadal pasuje. |
| `POST /api/v2/config/vault/check`, `GET /api/v2/config/vault/mounts` | `POST /api/v2/secretstore/{id}/check`, `GET /api/v2/secretstore/{id}/mounts` |
| `hasApproval` w formularzu lub kroku | `approval`. `hasApproval` nie ma żadnego efektu. |
| `awx: <name>` w formularzu | `runner: <name>`. Połączenie AWX to runner typu `awx`. |
| `type: multistep` w formularzu, z jego `steps` | `type: workflow`, z węzłami wskazującymi `runner`. Zobacz [Formularze workflow](forms/workflow.html). |
| Sekcja `awx:` config seed | Pozycje `runners:` z `type: awx` |
| `LOCK_PATH` | Nic: nie jest już odczytywana, blokada projektanta jest przechowywana w bazie danych. |
| Runner Node w trybie bazy danych, od wersji 7.3.0: `RTE_MODE=database` lub brak `RTE_MODE`, z `DB_*` bazy danych i `ENCRYPTION_SECRET` na runnerze | `RTE_MODE=outbound` lub `RTE_MODE=inbound`, bez `DB_*`. Runner dołącza raz z tokenem dołączenia (`RTE_JOIN_TOKEN`) albo zachowuje własny token: AnsibleForms samo przenosi wtedy jego wpis w **Połączenia → Runnery** do nowego trybu. Runner z config seed dostaje swój tryb właśnie tam (`rte_mode`). Zobacz [Tryby](rte/modes.html). |
| `RTE_REGISTER`, od wersji 7.3.0 (tylko tryb bazy danych) | Token dołączenia (`RTE_JOIN_TOKEN`): runner dodaje się sam i loguje się poświadczeniem AnsibleForms. |
| Poświadczenie `api` lub `userpass` w runnerze config seed, od wersji 7.3.0 | Poświadczenie rodzaju runnera (`credential_type: rte`, `awx`, `aap`, `ascender`, `semaphore`, `rundeck` lub `jenkins`), z jego serwerem w `url`. |
| Runner config seed z własnym `token` albo `username` i `password`, od wersji 7.3.0 | Poświadczenie rodzaju runnera w sekcji `credentials`, z jego serwerem w `url`, które runner wskazuje przez `credential:`. W międzyczasie seed tworzy jedno nazwane od runnera. |
| `AZURE_AUTHORITY_URI` i `AZURE_GRAPH_URI`, od wersji 7.3.0 | `ENTRA_AUTHORITY_URI` i `ENTRA_GRAPH_URI` |
| `azuread/` przed grupą lub użytkownikiem w roli, od wersji 7.3.0 | `entraid/` |
| Klucze poczty w `settings:` config seed (`mail_server`, `mail_port`, `mail_secure`, `mail_username`, `mail_password`, `mail_from`), od wersji 7.6.0 | Kanał pocztowy w `notifications:` (`notification_channels:` przed wersją 7.8.0), z poświadczeniem smtp z sekcji `credentials` albo z własnymi `server`, `port` i `secure` dla przekaźnika. W międzyczasie seed robi z nich kanał pocztowy `default`. Zobacz [Poczta](notification-channels/mail.html). |
| `forms_yaml` w `GET` i `PUT /api/v2/settings/config`, od wersji 7.6.0 | `config_yaml`. `PUT` z `forms_yaml` nadal działa i zapisuje ostrzeżenie w dzienniku. |
| `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE` i `config.yaml`, w pliku lub w bazie danych, od wersji 7.11.0 | Role, kategorie i stałe we własnych plikach albo w służącym do nich repozytorium. Pierwszy start przenosi je tam jednorazowo, po utworzeniu punktu przywracania. Szablon ytt lub plik tylko do odczytu pozostaje bez zmian i jest odczytywany do wersji 8.0. |
| `PUT /api/v2/settings/importConfig` i `/exportConfig`, od wersji 7.11.0 | Te same własne pliki. |
| `CONFIG_SEED_RELOAD_SECONDS`, od wersji 7.8.0 | `CONFIG_SEED_RELOAD_CRON` |
| `APP_URL` i `APP_TLS_VERIFY` na runnerze, od wersji 7.8.0 | `CONTROLLER_URL` i `CONTROLLER_TLS_VERIFY` |
| `AF_ROLE=app`, od wersji 7.8.0 | `AF_ROLE=controller` |
| Sekcje `oauth2:`, `syslog_servers:`, `notification_channels:` i `chat:` w config seedzie, od wersji 7.8.0 | `sso:`, `syslog:`, `notifications:` i `chat_assistant:` |
| `use_for_config` w repozytorium (API, config seed), od wersji 7.8.0 | `use_for_roles`, `use_for_categories` i `use_for_constants` |
| `provider: azuread` u dostawcy SSO w config seedzie lub w repozytorium, od wersji 7.8.0 | `provider: entraid` |
| `run_at` w harmonogramie, z `one_time_run: true` lub bez (API), od wersji 7.8.0 | `one_time_run` z chwilą uruchomienia, czasem ISO 8601 z przesunięciem lub `Z` |
| `schedule.run_at` w extra vars zaplanowanego zadania, od wersji 7.8.0 | `schedule.one_time_run`, ta sama chwila |
| Pola `mail_*` w `PUT /api/v2/settings` oraz `POST /api/v2/settings/mailcheck`, od wersji 7.6.0 | Kanał pocztowy oraz `POST /api/v2/notificationchannel/{id}/test` do jego przetestowania |
| Dawny połączony plik repozytorium z `roles:`, `categories:` lub `constants:`, od wersji 7.8.0 | Każdy klucz w osobnym pliku, na przykład `roles.yaml` z `controller_roles:`. 7.x nadal go odczytuje dla klucza, którego nie podaje żaden plik, z ostrzeżeniem; 8.0 już nie. Zobacz [Role](repositories/roles.html), [Kategorie](repositories/categories.html) i [Stałe](repositories/constants.html). |

`ENABLE_SSO` i `SSO_AUTO_LOGIN` nie są odczytywane od wersji 7.3.0. Pierwsze uruchomienie 7.3 przenosi je raz: `ENABLE_SSO=0` wyłącza wszystkich dostawców SSO, a `SSO_AUTO_LOGIN=1` zaznacza **Pomiń stronę logowania** u jedynego włączonego dostawcy. Potem są ignorowane: każde uruchomienie zapisuje ostrzeżenie w dzienniku, dopóki są ustawione, a każdy dostawca ma **Włączony** i **Pomiń stronę logowania** w **Dostęp → SSO**.

---

## Tagi obrazów

`latest` przechodzi na 7 wraz z 7.0.0. Aby pozostać na 6, używaj tagu `6` (lub `6.5`) zamiast `latest`. Wszystkie tagi są wymienione w [Tagi obrazów](installation/#image-tags).

---

## Wycofanie aktualizacji

Przed aktualizacją wykonaj kopię zapasową (**Ustawienia → Kopie zapasowe**): powrót do 6.5 jej wymaga. 6.5 uruchamia się na bazie danych zaktualizowanej do 7, ale bez swoich połączeń AWX, ustawień poczty, harmonogramów, ról i definicji źródeł danych, i pokazuje stronę schematu zamiast formularzy. Kroki opisuje [Powrót do starszego wydania](upgrading/index.html#going-back-to-an-older-release).
