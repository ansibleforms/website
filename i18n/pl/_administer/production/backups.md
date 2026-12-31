---
layout: default
title: "Kopie zapasowe"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Kopie zapasowe
{: .no_toc }

Nocne kopie zapasowe, ich zawartość, przywracanie i co jeszcze warto zachować
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co kopiować zapasowo

Nocna kopia zapasowa obejmuje bazę danych i lokalne pliki Projektanta. Resztę musisz kopiować samodzielnie:

| Co | W nocnej kopii zapasowej | Co zrobić |
|---|---|---|
| Baza danych | Tak | Nic |
| Lokalne formularze, role, kategorie, stałe, workflow, pliki zmiennych i inwentarze | Tak | Nic |
| Plik środowiska stron ustawień, `.env` | Tak, bez jego sekretów głównych | Zachowaj sekrety, jak niżej |
| `ENCRYPTION_SECRET` i `ACCESS_TOKEN_SECRET` | Nigdy, celowo | Trzymaj je w swoim menedżerze sekretów: bez sekretu szyfrowania nie da się odczytać poświadczeń z kopii zapasowej |
| Same kopie zapasowe | Nie: są na tym samym wolumenie co instancja | Kopiuj [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) na inny host albo [pobieraj](#download-and-import) kopie |
| Lokalne playbooki, przesłane pliki, certyfikaty i dzienniki | Nie | Twórz kopię [folderu trwałego](../how-it-works.html#in-the-persistent-folder) albo trzymaj playbooki w repozytorium |
| Klucz SSH i znane hosty | Nie | Twórz kopię folderu `.ssh` w [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Klony repozytoriów git | Nie: można je sklonować ponownie | Użyj **Push** dla tego, co na to czeka, bo niewypchnięta zmiana jest tylko w klonie |

W projekcie Docker Compose kopia całego folderu `data/` zawiera wszystkie pliki, łącznie z kluczem SSH, funkcjami niestandardowymi oraz rolami i kolekcjami Ansible.

---

## Nocne kopie zapasowe

AnsibleForms tworzy własną kopię zapasową każdej nocy o północy, w strefie czasowej [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (domyślnie UTC). Od wersji 7.8.0 to proces systemowy **Utwórz kopię bazy danych**, którego godzinę administrator zmienia w **Zadania > System** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); zobacz [Procesy systemowe](../jobs/system-tasks.html). Sterują tym te ustawienia:

| Zmienna | Domyślnie | Znaczenie |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Gdzie zapisywane są kopie zapasowe, każda w folderze ze znacznikiem czasu |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Ile automatycznych kopii zapasowych jest przechowywanych, nocnych i tych sprzed aktualizacji, `0` zachowuje wszystkie; do wersji 7.5 domyślnie `7` |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | Polecenie, które zrzuca bazę danych |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | Polecenie, które odtwarza zrzut przy przywracaniu |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Jak długo mogą trwać zrzut i przywracanie |

Użytkownicy z opcją roli `allowBackupOps` mogą też w dowolnej chwili utworzyć kopię zapasową przyciskiem **Utwórz kopię zapasową** na stronie **Kopie zapasowe**. Retencja usuwa tylko te automatyczne kopie zapasowe, a liczą się do niej tylko kopie z użytecznym zrzutem, więc seria nieudanych nocy nigdy nie wypycha ostatniej dobrej.

Zanim aktualizacja zmieni bazę danych, worker najpierw tworzy zwykłą kopię zapasową, raz na wydanie, o nazwie *Before the upgrade to &lt;version&gt;*. Pojawia się na stronie **Kopie zapasowe**. Od wersji 7.15.0 retencja liczy ją i usuwa razem z nocnymi; wcześniej nigdy nie była usuwana. Jeśli się nie uda (brak narzędzia do zrzutu, brak prawa zapisu w `BACKUP_PATH`), aktualizacja zatrzymuje się i podaje przyczynę, więc aplikacja nigdy nie startuje na częściowo zaktualizowanej bazie danych. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` aktualizuje bez kopii zapasowej.

Polecenia mogą być nakładkami, np. `docker exec <container> mysqldump`, o ile ich pierwsze słowo istnieje lokalnie. Od wersji 7.3.0 uruchamiają się bez powłoki: cudzysłowy i `$NAME` ze środowiska polecenia działają, ale `;`, `|`, `&&`, `>` i `<` są odrzucane.

---

## Uprawnienia w bazie danych

Zrzut działa jako [`DB_USER`](../customization/server.html#env_DB_USER) i nie potrzebuje więcej uprawnień niż sama aplikacja:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

Zrzut jest wykonywany z `--no-tablespaces`, więc globalne uprawnienie `PROCESS` nie jest potrzebne, i pomija tabele opisujące działające procesy (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). Przywracanie odtwarza go jako ten sam użytkownik. Strona **Stan** pokazuje ostrzeżenie przy sprawdzeniu **Użytkownik bazy danych**, gdy użytkownik ma uprawnienia do każdej bazy danych, tak jak `root`.

---

## Co zawiera kopia zapasowa

Każda kopia zapasowa to folder w `BACKUP_PATH`, nazwany od jej znacznika czasu UTC (`YYYYMMDDHHmmss`), zawierający:

| Plik | Zawartość |
|------|---------|
| `ansibleforms.sql` | Zrzut bazy danych `AnsibleForms`: użytkownicy, grupy, poświadczenia, zadania, ustawienia, ślad audytu |
| `config.yaml` | Plik z [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), przestarzały od wersji 7.11.0, dopóki istnieje |
| `forms/` | Folder z [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Foldery z [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) i [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), od wersji 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Foldery z [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) i [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), od wersji 7.11.0 |
| `staging/` | Folder z [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), od wersji 7.11.0 |
| `managed.env` | Plik środowiska zapisywany przez strony ustawień, bez `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` i `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | Opis kopii zapasowej |

Każdy folder ma swoje dowiązania symboliczne, wymienione w `<folder>-links.json`; folder nieustawiony lub nieistniejący jest pomijany. Strona kopii zapasowych pokazuje jedno pole na każdy zawarty folder.

Playbooki z [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) **nie** trafiają do kopii zapasowej: należą do runnera i mogą być duże. Trzymaj je w repozytorium albo sam zabezpieczaj ten folder lub trwały wolumen.

Kopia zapasowa, której zrzut się nie udał, jest z powrotem usuwana i zapisywana w dzienniku jako błąd. Strona **Stan** ostrzega, gdy nie ma żadnej kopii zapasowej lub gdy najnowsza ma więcej niż dwa dni, pokazuje problem, gdy najnowsza nie ma użytecznego zrzutu, i sprawdza, czy narzędzie do zrzutu istnieje.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) dotyczy natomiast punktów przywracania projektanta (domyślnie 60 dni).

---

## Pobieranie i importowanie

Kopia zapasowa opuszcza hosta i wraca na niego lub trafia na inny jako jeden plik `.tar.gz`, ze strony **Kopie zapasowe**:

| Akcja | Co robi |
|---|---|
| **Pobierz** | W menu wiersza kopii zapasowej i na jej stronie, od wersji 7.4.0. Zapisuje folder kopii zapasowej jako `ansibleforms-backup-<folder>.tar.gz`. |
| **Importuj kopię zapasową** | Nad listą, od wersji 7.11.0. Przyjmuje pobrany plik i opcjonalny opis, który zastępuje własny opis archiwum, i dodaje go do listy jako nową kopię zapasową. Niczego jeszcze nie przywraca. |

Import przyjmuje najwyżej 10 GiB, a po rozpakowaniu 20 GiB. Archiwum, które nie jest kopią zapasową utworzoną przez AnsibleForms lub nie ma zrzutu bazy danych, jest odrzucane. Obie akcje są zapisywane w [śladzie audytu](../observability/audit-log.html). Pobrany plik zawiera całą bazę danych i plik środowiska z pozostałymi poświadczeniami, takimi jak `DB_PASSWORD`, więc chroń go tak samo jak samą instancję.

---

## Przywracanie kopii zapasowej

Przywracaj ze [strony **Kopie zapasowe**](../gui/administration.html#restore), z zaznaczonym **Utwórz nową kopię zapasową przed przywróceniem**. Przywracanie:

* odtwarza `ansibleforms.sql`, który zastępuje całą bazę danych; od wersji 7.3.0 kopia zapasowa starszego wydania jest potem ponownie aktualizowana, jak przy starcie nowego wydania, a łatka, która się nie powiedzie, jest zgłaszana. Od wersji 7.14.0 tabele, których kopia nie zawiera, dodane przez nowsze wydanie, są przed tą aktualizacją usuwane, bo inaczej token połączenia AWX i dane logowania serwera poczty mogłyby zostać utracone
* kopiuje z powrotem `config.yaml`, gdy kopia go zawiera, i zastępuje każdy zawarty folder jego kopią: pliki, których nie ma w kopii, są usuwane zamiast zachowywane, dowiązania i tryb folderu zostają, a nieudana kopia przywraca folder. Folder, którego kopia nie zawiera, jak w kopii sprzed wersji 7.11.0 zawierającej tylko formularze, zostaje bez zmian
* **nie** przywraca `managed.env`, bo opisuje on hosta, z którego pochodzi kopia zapasowa. Przycisk **Przywróć środowisko** przywraca go na żądanie, zachowuje bieżący plik jako `.env.bak` i wymaga restartu.

Aby wrócić do starszego wydania, przywróć kopię zapasową, gdy działa **tamto** wydanie, lub ręcznie, nigdy w nowszym, które od razu ponownie aktualizuje bazę danych: zobacz [Powrót do starszego wydania](../upgrading/index.html#going-back-to-an-older-release).

Kopia zapasowa bez użytecznego zrzutu jest odrzucana; od wersji 7.14.0 także ta, której zrzut jest urwany, zanim cokolwiek zostanie zmienione. Przywracanie, które zawiedzie w połowie, zostawia bazę danych przywróconą częściowo: usuń przyczynę i uruchom przywracanie ponownie, zanim AnsibleForms uruchomi się od nowa.

Zadania, które działały w chwili tworzenia kopii zapasowej, wracają jako `abandoned`, bo nic już ich nie śledzi.

Na nowym hoście ustaw ten sam `ENCRYPTION_SECRET` przed przywróceniem, inaczej zapisanych poświadczeń nie da się odszyfrować. Jeśli klucz jest inny, zobacz [Przywracanie](../security/secrets/backups-and-loss.html#restoring-it).
