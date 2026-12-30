---
layout: default
title: "Administracja"
parent: "Przegląd interfejsu"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 6ec9ee75ea74b068a3176a6ea90526f731feaf60
---

# Administracja
{: .no_toc }

Menu Ustawienia: system, wygląd, dostęp i połączenia, oraz strony obserwowalności
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Menu Ustawienia

**Ustawienia** w nagłówku otwierają strony administracyjne, pogrupowane w menu po lewej w sekcjach **System**, **Wygląd**, **Dostęp** i **Połączenia**. Każda pozycja jest widoczna tylko dla użytkownika z opcją roli, której wymaga jej strona: `allowBackupOps` dla **Kopie zapasowe** i `showSettings` dla wszystkich pozostałych stron. Od wersji 7.3.0 trzy opcje otwierają część z nich bez reszty:

| Opcja roli | Otwiera |
|---|---|
| `showAppearanceSettings` | Strony **Wygląd** |
| `showAccessSettings` | Strony **Dostęp**, z wyjątkiem **LDAP**, **SSO** i **Poświadczenia**, od wersji 7.13.0; można zmieniać tylko to, co nie ma więcej uprawnień niż sam użytkownik |
| `showConnectionsSettings` | Strony **Połączenia**, z wyjątkiem **Syslog** i **Śledzenie**, oraz **Poświadczenia** (od 7.15.0 w **Dostęp**), **SSH**, **Asystent czatu** i **MCP** (od 7.14.0 w **System**); repozytoria, magazyny sekretów i chronione poświadczenia może zmieniać tylko administrator |

Opcje ról opisuje strona [Role](../repositories/role-options.html).

---

## Listy i strony rekordów

Od wersji 7.3.0 listy ustawień i strony rekordów mają wspólny układ, z elementami sterującymi w osobnym wierszu pod tytułem:

| Element | Jak działa |
|---|---|
| Pole wyszukiwania | Pierwsze w tym wierszu na każdej stronie ustawień i stronie rekordu. Słowo zawęża od razu wszystkie karty: pasujące pola, wiersze lub linie są pokazywane pod nazwą swojej karty |
| Rozmiar strony | Tabela pokazuje tyle wierszy, ile mieści się na ekranie, dopóki nie zostanie wybrany rozmiar strony: 10, 20, 50 lub 100 |
| Kolumny | Każda nazwana kolumna sortuje, a pusta komórka pokazuje `–`. Od wersji 7.1.0 szerokość kolumny zmienia się, przeciągając linię po prawej stronie jej nagłówka; podwójne kliknięcie przywraca jej własną szerokość |
| Przycisk **Kolumny** | Pokazuje lub ukrywa kolumny. **Zapisz jako ustawienie wstępne** zachowuje wybór pod nazwą, w tej przeglądarce |
| **Eksportuj CSV** | Zapisuje zaznaczone wiersze, a gdy żaden nie jest zaznaczony, wszystkie wiersze pasujące do wyszukiwania, ze wszystkimi ich kolumnami |
| Pola wyboru | Wiersze mają je tylko tam, gdzie z zaznaczonymi wierszami można coś zrobić, a menu wiersza (⋮) oferuje tę samą akcję |
| Menu wiersza | Krótkie etykiety, takie jak **Edytuj** i **Usuń**. Lista z kolumną **Włączony** ma ją na pierwszym miejscu i w menu każdego wiersza oferuje **Włącz** lub **Wyłącz**, w zależności od stanu |

Listy z kolumną **Włączony** to dostawcy SSO, katalogi LDAP, runnery, harmonogramy, kanały powiadomień, serwery syslog, ogłoszenia, etykiety i wersje zastrzeżenia, a od 7.9.0 repozytoria, rejestry, poświadczenia, magazyny sekretów, bazy danych i buildery, a od 7.13.0 kolektory śladów.

---

## System

Sama instancja: jej ustawienia, jej kopie zapasowe oraz, od 7.14.0, jej klucz SSH, jej asystent czatu i jej serwer MCP.

| Strona | Do czego służy |
|---|---|
| **Ogólne** | Zmienne środowiskowe serwera, w kartach, od 7.14.0 **Serwer**, **Baza danych**, **Foldery**, **Przechowywanie**, **Kopie zapasowe**, **Git**, **YTT** i **Rejestrowanie**. Pomija te, które zmienia inna strona (**Zadania**, **Bezpieczeństwo**, **MCP**, **Asystent czatu**, [zadania systemowe](../jobs/system-tasks.html)), i te, które ustawia tylko środowisko, np. `OTEL_*`. Zobacz [Zmienne środowiskowe](../customization/). |
| **Zadania** | Od 7.14.0, jak działają zadania i co może uruchomienie, w kartach: **Uruchamianie**, **Wyjście**, **Limity**, **Przesyłanie** i **AWX / Ascender**. Do wersji 7.13 te ustawienia były w **Ogólne**. Zobacz [Funkcje](../customization/features.html). |
| **Kopie zapasowe** | Tworzenie, przywracanie i usuwanie kopii zapasowych bazy danych i lokalnych folderów Projektanta. Zobacz [Kopie zapasowe](../production/backups.html). |
| **SSH** | Para kluczy, którą aplikacja łączy się z git, oraz znane hosty. Do wersji 7.13 w **Połączenia**. Zobacz [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Bezpieczeństwo** | Od 7.14.0 reguły chroniące instancję, w kartach: **Logowanie**, **Tokeny**, **HTTPS**, **Nagłówki** i **Wyrażenia**. Do wersji 7.13 te ustawienia były w **Ogólne**. Zobacz [Zmienne bezpieczeństwa](../customization/security.html). |
| **Asystent czatu** | Dostawca AI asystenta czatu. Do wersji 7.13 w **Połączenia**. Zobacz [Asystent czatu](../chat/). |
| **MCP** | Serwer MCP dla agentów AI. Do wersji 7.13 w **Połączenia**. Zobacz [MCP](../mcp/). |

![Ustawienia > Ogólne](../assets/screenshots/settings.jpg)

### Kopie zapasowe

Lista kopii zapasowych, nocnych i ręcznych: **Utwórz kopię zapasową** tworzy ją od razu, a menu wiersza zawiera **Otwórz**, **Pobierz**, **Przywróć** i **Usuń**. Od wersji 7.11.0 **Importuj kopię zapasową** wczytuje pobraną kopię, z tego lub innego hosta.

![Ustawienia > Kopie zapasowe](../assets/screenshots/backups.jpg)

### Przywracanie

**Przywróć** pokazuje, co zawiera kopia zapasowa, a następnie ją przywraca; opcja **Utwórz nową kopię zapasową przed przywróceniem (zalecane)** jest domyślnie zaznaczona.

![Przywracanie kopii zapasowej](../assets/screenshots/restore.jpg)

---

## Wygląd

Jak instancja wygląda dla wszystkich i jakie komunikaty wyświetla.

| Strona | Do czego służy |
|---|---|
| **Wartości domyślne** | Motyw, język, widok formularzy, strefa czasowa, format daty i szerokość menu użytkowników, którzy niczego nie wybrali. Zobacz [Wartości domyślne](../appearance.html#defaults). |
| **Branding** | Od wersji 7.12.0 jedna strona z trzema kartami: [nazwa](../appearance.html#name) aplikacji, [logo](../appearance.html#logo) w nagłówku i [ikona](../appearance.html#icon) na karcie przeglądarki. |
| **Linki** | Link do Projektanta i, od 7.14.0, do Obserwowalności oraz twoje własne linki i menu w nagłówku. Zobacz [Linki](../appearance.html#links). |
| **Etykiety** | Etykiety obok logo, na przykład PRODUCTION i EU. Zobacz [Etykiety](../appearance.html#labels). |
| **Ogłoszenia** | Komunikaty pod nagłówkiem, każdy od swojego początku do końca. Zobacz [Ogłoszenia](../announcements.html). |

---

## Dostęp

Kto może się zalogować i co może robić po zalogowaniu.

| Strona | Do czego służy |
|---|---|
| **Zastrzeżenie** | Warunki, które każdy użytkownik akceptuje raz, i kto zaakceptował którą wersję. Zobacz [Zastrzeżenie](../disclaimer.html). |
| **Użytkownicy** | Użytkownicy lokalni oraz z LDAP i jednokrotnego logowania. Zobacz [Użytkownicy i grupy](../users-and-groups.html). |
| **Grupy** | Grupy lokalne oraz z LDAP i jednokrotnego logowania. Zobacz [Użytkownicy i grupy](../users-and-groups/local-group.html). |
| **Role** | Role: kto je ma i na co pozwalają. Zobacz [Role](../repositories/roles.html). |
| **Delegacje** | Kto za kogo zatwierdza podczas nieobecności, od wersji 7.12.0. Zobacz [Zarządzanie delegacjami](../profile/approvals/managing.html). |
| **LDAP** | Logowanie przez katalog LDAP lub Active Directory. Zobacz [LDAP](../authentication/ldap.html). |
| **SSO** | Jednokrotne logowanie przez dostawców Entra ID lub OpenID Connect. Zobacz [Uwierzytelnianie](../authentication/). |
| **Poświadczenia** | Konta i sekrety, których używają formularze, playbooki i połączenia. Do wersji 7.14 w **Połączenia**. Zobacz [Poświadczenia](../credentials.html). |

![Dostęp > LDAP, główny katalog](../assets/screenshots/ldap.jpg)

![Dostęp > Poświadczenia, karta Logowanie poświadczenia](../assets/screenshots/credentials.jpg)

---

## Połączenia

Systemy, z którymi łączy się AnsibleForms, i dane, którymi się w nich loguje.

| Strona | Do czego służy |
|---|---|
| **Repozytoria** | Repozytoria git, z których pochodzą formularze i playbooki. Zobacz [Repozytoria git](../repositories/). |
| **Rejestry** | Rejestry kontenerów, do których wypychane są środowiska wykonawcze, od 7.9.0. Zobacz [Rejestry](../registries.html). |
| **Magazyny sekretów** | HashiCorp Vault i CyberArk, z których można odczytywać poświadczenia. Zobacz [Magazyny sekretów](../secret-stores/). |
| **Bazy danych** | Bazy danych, które odpytują formularze, każda ze swoim poświadczeniem. Zobacz [Bazy danych](../databases.html). |
| **Runnery** | Miejsca, w których działają zadania: runnery AnsibleForms dla playbooków oraz AWX i podobne dla szablonów. Zobacz [runnery](../runners.html). |
| **Buildery** | Buildery, które budują obrazy środowisk wykonawczych, od 7.9.0. Zobacz [Builder AnsibleForms](../rte/builder.html). Karta **Ustawienia** każdego buildera ustawia jego **Maks. równoczesnych buildów**. |
| **Powiadomienia** | Serwery SMTP, Slack, Microsoft Teams, Telegram i webhooki. Zobacz [Kanały powiadomień](../notification-channels.html). |
| **Syslog** | Serwery syslog, które odbierają dziennik serwera, dziennik audytu lub oba. Zobacz [Syslog](../production/logs.html#syslog). |
| **Śledzenie** | Kolektory, do których trafia ślad OpenTelemetry każdego zadania, od 7.13.0. Zobacz [Śledzenie](../production/tracing.html). |

---

## Obserwowalność

Jak działa instancja i co się na niej wydarzyło, od wersji 7.13.0 w **Obserwowalność** w nagłówku. Poniższe strony to strony wersji 7.14.0; zobacz [Strony obserwowalności](../observability/).

| Strona | Co pokazuje |
|---|---|
| [**Podsumowanie**](../observability/summary.html) | Co wymaga uwagi, zadania z danego okresu i ogólny stan systemu |
| [**Zadania**](../observability/jobs.html) | Zadania zaplanowane, działające i oczekujące teraz oraz te, które zakończyły się w danym okresie |
| [**Topologia**](../observability/topology.html) | Węzły kontrolera, runnery i buildery oraz sposób połączenia każdego z nich |
| [**Stan**](../observability/status.html) | Kondycja instancji i systemów, od których zależy |
| [**Analizy**](../observability/insights.html) | **Uruchomienia formularzy**, **Zmiany na hostach**, **Błędy na hostach** i **Zatwierdzenia**: co przyniosły ostatnie dni |
| [**Zasoby**](../observability/resources.html) | **Moc obliczeniowa**, **Pamięć**, **Sieć** i **Pamięć masowa**: czego używa serwer |
| [**Połączenia**](../observability/connections.html) | **Repozytoria**, **Runnery**, **Buildery** i **Powiadomienia**: czy działają i nadążają |
| [**Dziennik audytu**](../observability/audit-log.html) | Kto co zmienił i czy było to dozwolone |
| [**Dziennik serwera**](../production/logs.html) | Własny dziennik serwera, do rozwiązywania problemów |

### Dziennik serwera

Wiersze dziennika z okresu wybranego obok tytułu, przy otwarciu z dzisiaj, od najnowszych i śledzone w miarę zapisywania. Karty i wykres liczą błędy i ostrzeżenia, a kliknięcie dnia na wykresie pokazuje tylko ten dzień. Pole wyszukiwania znajduje tekst w wierszach, a **Eksportuj CSV** zapisuje te znalezione. Zobacz [Strona Dziennik serwera](../production/logs.html#the-server-log-page).

![Obserwowalność > Dziennik serwera](../assets/screenshots/logs.jpg)

---

## Dokumentacja API

**Dokumentacja API** w menu pomocy (znak zapytania w nagłówku) prowadzi do Swagger UI API REST pod adresem `/api/v2/docs`. Zobacz [API](../api/).

![Interfejs Swagger](../assets/screenshots/swagger.jpg)
