---
layout: default
title: "Konfiguracja w git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Konfiguracja w git
{: .no_toc }

Wszystkie ustawienia przechowywane w repozytorium git, odczytywane i zapisywane w obu kierunkach
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów, którzy chcą przeglądać i wersjonować w git ustawienia, użytkowników i połączenia AnsibleForms, od wersji 7.8.0.

---

## Typy zastosowania

Krok **Zastosowanie** repozytorium, w jego kreatorze i na karcie **Zastosowanie** jego strony, określa, co aplikacja z niego bierze. Typy są pogrupowane pod sześcioma nagłówkami, każdy z liczbą zawartych typów, na przykład **Projektant (8)**. Każdy typ ma własne pole wyboru i krótki wiersz mówiący, co repozytorium dla niego zawiera; pole przy nagłówku zaznacza lub odznacza wszystkie typy tego nagłówka, które można zaznaczyć.

| Nagłówek | Typy zastosowania (flaga) |
|---|---|
| **Projektant** | **Kategorie** (`use_for_categories`), **Stałe** (`use_for_constants`), **Formularze** (`use_for_forms`), **Inwentarze** (`use_for_inventories`), **Playbooki** (`use_for_playbooks`), **Workflowy** (`use_for_workflows`), **Środowiska wykonawcze** (`use_for_rte`, od 7.9.0), **Typy poświadczeń** (`use_for_credential_types`, od 7.15.0) |
| **Zadania** | **Harmonogramy** (`use_for_schedules`) |
| **System** | **Ogólne** (`use_for_general`, obejmuje też ustawienia stron **Zadania** i **Bezpieczeństwo**) oraz, do wersji 7.13 w **Połączenia**, **SSH** (`use_for_ssh`), **Asystent czatu** (`use_for_chat_assistant`) i **MCP** (`use_for_mcp`) |
| **Wygląd** | **Wartości domyślne** (`use_for_defaults`), **Logo** (`use_for_logo`), **Ikona** (`use_for_icon`), **Nazwa** (`use_for_name`), **Linki** (`use_for_links`), **Etykiety** (`use_for_labels`), **Ogłoszenia** (`use_for_announcements`) |
| **Dostęp** | **Zastrzeżenie** (`use_for_disclaimer`), **Użytkownicy** (`use_for_users`), **Grupy** (`use_for_groups`), **Role** (`use_for_roles`), **Delegacje** (`use_for_delegations`, od 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Połączenia** | **Repozytoria** (`use_for_repositories`), **Poświadczenia** (`use_for_credentials`), **Magazyny sekretów** (`use_for_secret_stores`), **Rejestry** (`use_for_registries`, od 7.9.0), **Bazy danych** (`use_for_databases`), **Runnery** (`use_for_runners`), **Powiadomienia** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Śledzenie** (`use_for_tracing`, od 7.13.0) |

**Formularze**, **Typy poświadczeń**, **Inwentarze**, **Playbooki**, **Workflowy** i **Środowiska wykonawcze** można zaznaczyć w kilku repozytoriach. Formularz uruchamia playbooki pierwszego repozytorium **Playbooki**, chyba że wskaże własne przez `playbookRepository`. Każdy inny typ należy najwyżej do jednego repozytorium, a drugie jest odrzucane przez API i przez config seed. Typ, który ma inne repozytorium, jest pokazany jako zaznaczony na szaro i wyłączony, z podpowiedzią wskazującą to repozytorium: `Already managed by the "platform" repository`.

Włączanie i wyłączanie typu zastosowania to zmiana zastrzeżona dla administratora, tak jak **Uri** i **Gałąź** (zobacz [Kto może zmieniać repozytorium](adding.html#who-may-change-a-repository)).

---

## Gdzie repozytorium je przechowuje

Repozytorium przechowuje typ w dowolnym pliku YAML, o dowolnej nazwie, w dowolnym folderze: klucz najwyższego poziomu pliku mówi, jaki typ zawiera. Ten klucz to `controller_` i klucz typu: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Tylko środowiska wykonawcze mają inny, `runner_execution_environments:`. Sprawdzany jest każdy plik `.yaml` lub `.yml` repozytorium, na dowolnej głębokości, z pominięciem ukrytych plików i folderów. Plik może zawierać kilka typów, a typ może być rozłożony na wiele plików.

| Klucz | Zawiera |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | jedną mapę, dla tego, co aplikacja ma w jednym egzemplarzu; podaje ją najwyżej jeden plik |
| `controller_users:` | listę użytkowników, każdy rozpoznawany po swoim `type` (lokalny, gdy pominięty) i swoim `username` |
| `controller_disclaimer:` | listę wersji, każda rozpoznawana po swoim `version` |
| `controller_approval_delegations:` | listę delegacji, każda rozpoznawana po swoim `user` i `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | role i kategorie jako listy, stałe jako jedną mapę: zobacz [Role](roles.html), [Kategorie](categories.html), [Stałe](constants.html) |
| `runner_execution_environments:` | lista [środowisk wykonawczych](../rte/designer.html), każde rozpoznawane po `name`, unikalnym we wszystkich repozytoriach (`runner_rte:` przed 7.10.0, nadal odczytywane) |
| `controller_credential_types:` | lista [własnych typów poświadczeń](../credentials/custom-types.html), każdy znajdowany po swoim `name`, unikalnym w repozytoriach; od 7.15.0 |
| każdy inny klucz `controller_` | listę wpisów, każdy rozpoznawany po swoim `name` |

Obiekt jest rozpoznawany po nazwie w obrębie swojego typu, nigdy po pliku: wpis przeniesiony do innego pliku zachowuje swój obiekt. Zwykły klucz (`credentials:`, `roles:` pliku wymagań Galaxy, `labels:` pliku zmiennych) nie należy do żadnego typu, a aplikacja nigdy go nie odczytuje ani nie zapisuje. Formularz nigdy nie jest plikiem typu, a klucz typu, do którego repozytorium nie jest używane, pozostaje nietknięty, z uwagą w wyniku pull.

### Role, kategorie i stałe

Każde z tych trzech to osobny typ zastosowania, przypisany najwyżej jednemu repozytorium, i ma własną stronę: [Role](roles.html), [Kategorie](categories.html) i [Stałe](constants.html).

Każde jest odczytywane z tych plików swojego repozytorium, które podają jego klucz na najwyższym poziomie, o dowolnej nazwie i w dowolnym folderze; jeden plik może podać wszystkie trzy. Każde może być rozłożone na kilka plików, każda rola, kategoria lub stała podana raz: Projektant pokazuje pliki kategorii i stałych obok ich edytorów, gdzie dodajesz folder lub plik i usuwasz plik. Klucz, którego nie zawiera żadne repozytorium, pozostaje lokalny, w plikach swojego lokalnego folderu: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) lub [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Te, które `config.yaml` jeszcze zawiera, przestarzały od wersji 7.11.0, są tam przenoszone przy starcie.

{: .note }
> Dawny połączony plik repozytorium, ze zwykłymi kluczami `roles:`, `categories:` i `constants:`, jest nadal odczytywany w 7.x dla klucza, którego nie podaje żaden plik: jest to przestarzałe od wersji 7.8.0 i nieodczytywane w 8.0, o czym informują dziennik serwera, wynik pull i strona repozytorium. Przenieś każdy klucz do osobnego pliku, na przykład `roles.yaml` z `controller_roles:`. Od wersji 7.9.0 konfiguracja bazowa przy starcie oddaje swoje kategorie i stałe ich lokalnym folderom i zachowuje role, których nie zawiera żadne repozytorium.

Dawnego przełącznika **Używać do konfiguracji?** już nie ma: zaktualizowana instancja nadaje **Role**, **Kategorie** i **Stałe** repozytorium, które go miało. Config seed, wpisy `controller_repositories:` repozytorium i API nadal przyjmują `use_for_config` jako przestarzały alias tych trzech, z ostrzeżeniem.

---

## W obu kierunkach: git i aplikacja

Repozytorium używane do typu jest synchronizowane z aplikacją w obu kierunkach, a uruchamiana pozostaje baza danych aplikacji.

| Kierunek | Co się dzieje |
|---|---|
| Z git do aplikacji | Po każdym pull, klonowaniu lub resecie repozytorium oraz przy starcie serwera jego pliki są wczytywane: nowa nazwa tworzy obiekt, zmieniony wpis go zmienia, usunięty wpis go usuwa. Po resecie obiekt bez wpisu zostaje za to w aplikacji, odłączony od repozytorium |
| Z aplikacji do git | Zapis w aplikacji trafia z powrotem do pliku wpisu: tylko zmienione pola, z zachowaniem komentarzy pliku, innych kluczy i innych wpisów. Nowy obiekt trafia na koniec pierwszego pliku podającego klucz typu, a w przeciwnym razie do utworzonego w katalogu głównym pliku o nazwie typu (`credentials.yaml`, `delegations.yaml`); usunięcie usuwa jego wpis. Czeka na **Push** repozytorium |

To, co wpis pomija lub celowo usuwa, podlega dwóm regułom, poza rolami, kategoriami i środowiskami wykonawczymi:

- **Klucz usunięty** z wpisu listy wraca do wartości, którą dostaje nowy obiekt; zachowywany jest tylko sekret. W typie, który jest jedną mapą, np. `controller_defaults:`, to, co plik pomija, zostaje takie, jakie ma aplikacja.
- **`state: absent`** we wpisie listy usuwa jego obiekt, tak jak usunięcie wpisu, także po resecie. Config seed tego nie przyjmuje.

Niektóre wpisy nie są stosowane w swojej postaci, o czym mówi wynik pull:

| Wpis | Co się dzieje |
|---|---|
| Nieprawidłowy | Tylko on jest odrzucany, z podaniem miejsca i przyczyny; obiekt o tej nazwie pozostaje bez zmian, a pozostałe wpisy są stosowane |
| Dwa o tej samej nazwie | Oba są odrzucane, z podaniem obu miejsc |
| Wskazuje obiekt, którego jeszcze nie ma, jak runner swoje poświadczenie | Czeka i jest odczytywany ponownie przy następnym pull tego typu |
| Usunięty, gdy coś nadal używa jego obiektu | Odrzucany: obiekt jest zachowywany, dopóki coś go używa |
| Zmieniona nazwa w git | Zmiana jest rozpoznawana, gdy z pliku znika jedna nazwa i pojawia się w nim jedna nowa, a reszta się nie zmienia: obiekt zachowuje swoje sekrety i to, co go używa |
| Zadeklarowany także przez [config seed](../seed/) | Nie jest stosowany: obiekt z seeda lub zadeklarowane w nim pole strony nadal należy do seeda |

### Włączanie i wyłączanie zastosowania

Zapisanie repozytorium z włączonym lub wyłączonym typem najpierw pyta, co zrobić, i pokazuje, co zmiana spowoduje.

| Zmiana | Pytanie | Co robi |
|---|---|---|
| Włączenie | **Włącz Poświadczenia**: `Używać platform dla: Poświadczenia?` | Wykonywany jest pull repozytorium i wczytywane są jego wpisy; przy nazwie istniejącej w obu wygrywa git; pozostałe obiekty aplikacji są zapisywane w repozytorium, czekając na **Push**, bez swoich sekretów |
| Wyłączenie | **Wyłącz Poświadczenia**: `Przestać używać platform dla: Poświadczenia?` | Wykonywany jest jeszcze jeden pull repozytorium, a potem jego obiekty są odłączane: zostają w aplikacji bez zmian, a pliki w git pozostają nietknięte |
| Kilka | **Zmień użycie**: `Zmienić, do czego służy platform?` | Jedno pytanie, z sekcją dla każdego typu, potwierdzane przyciskiem **Zapisz użycie** |

Pytanie wymienia też, co zostaje w aplikacji: obiekty z config seed, runnery, które [zarejestrowały się same](../runners/list.html#registration-in-database-mode) w trybie bazy danych, oraz te oczekujące na zatwierdzenie. Następnie komunikat mówi, co wziął każdy typ, na przykład `Poświadczenia: 2 wczytano z jego plików, 3 zapisano w repozytorium (czeka na Push), 1 zastąpiono przez git, 0 zachowano w tej aplikacji.`

### Co pokazuje wynik pull

**Pokaż wynik ostatniego pull** repozytorium zawiera po wyniku samego git jeden wiersz na typ.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Obiekt przechowywany w repozytorium pokazuje na swojej stronie **Repozytorium: platform** (nazwę swojego repozytorium), z plikiem swojego wpisu w podpowiedzi. Jego zapis zapisuje ten plik, a **Push** repozytorium wysyła go do git.

---

## Sekrety

Git nigdy nie zawiera jawnego sekretu: pole sekretu we wpisie to tylko odwołanie `${ENV}`, rozwiązywane ze środowiska. Hasła, tokeny, sekrety klienta i klucze zapisuje się jako `${SEED_RTE_TOKEN}`, jak w [config seedzie](../seed/). Wpis z jawnym sekretem lub wskazujący nieustawioną zmienną jest odrzucany i wymieniany w wyniku pull; tak samo zmienna samego serwera (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Sekret pominięty we wpisie zachowuje ten z bazy danych aplikacji, a aplikacja zapisuje własne obiekty w git bez ich sekretów.

Sekret wpisany w aplikacji dla obiektu, którego wpis podaje go jako odwołanie `${ENV}`, jest odrzucany: zmień zmienną albo wpis w git. Jak ustawić zmienne na każdej platformie, opisuje strona [Sekrety ze środowiska](../secrets-from-the-environment.html).

---

## Projektant a te pliki

Projektant trzyma się z dala od plików należących do typów zastosowania, więc edycja formularza nigdy nie zmienia ustawienia. Nigdy nie wyświetla, nie odczytuje, nie zapisuje ani nie usuwa pliku podającego klucz typu, który zawiera jego repozytorium, ani obrazów wskazanych przez taki plik. Odmawia też zapisania pliku, którego zawartość podawałaby klucz typu, a wczytywanie formularzy nigdy nie odczytuje takiego pliku jako formularza.

---

## Każdy typ, z przykładem

Wpisy każdego typu mają format config seeda, więc element seeda i wpis repozytorium są wymienne. [Każdy typ z przykładem](config-types.html) pokazuje YAML każdego z nich:

- [Kategorie, stałe i role](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Środowiska wykonawcze](config-types.html#execution-environments){: #execution-environments}
- [Harmonogramy](config-types.html#schedules){: #schedules}
- [Ogólne](config-types.html#general){: #general}
- [Wartości domyślne, logo, ikona, nazwa i linki](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Etykiety i ogłoszenia](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Zastrzeżenie](config-types.html#disclaimer){: #disclaimer}
- [Użytkownicy i grupy](config-types.html#users-and-groups){: #users-and-groups}
- [Delegacje zatwierdzeń](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP i SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repozytoria](config-types.html#repositories){: #repositories}
- [Poświadczenia, magazyny sekretów i bazy danych](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Rejestry](config-types.html#registries){: #registries}
- [Runnery](config-types.html#runners){: #runners}
- [Wyłączone](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Powiadomienia i syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Asystent czatu i MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
