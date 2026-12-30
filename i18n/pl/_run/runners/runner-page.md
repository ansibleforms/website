---
layout: default
title: "Ustawienia runnera"
parent: "Podłączanie runnera"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Ustawienia runnera
{: .no_toc }

Jego karty, ustawienia runnera AnsibleForms oraz Testuj połączenie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Karty

Strona runnera pokazuje jego pola na kartach, a do tego to, co na nim działa:

| Karta | Co zawiera |
|---|---|
| Szczegóły | Nazwa, opis, **Typ** i **Wersja**, potem przełączniki **Domyślny** i **Włączony**. Dla runnera AnsibleForms także jego **Tryb**, czyli `RTE_MODE`, z którym działa (zobacz [Tryby](../rte/modes.html)), a w trybie gniazda jego **Połączenie** |
| Ustawienia | Tylko dla runnera AnsibleForms: jego **Obraz domyślny**, jego **Obraz** i jego ustawienia (zobacz [Karta Ustawienia](#the-settings-tab)) |
| Poświadczenia | **Poświadczenie**, którym się loguje, czyli poświadczenie z Połączenia > Poświadczenia typu runnera, które zawiera jego token lub login i adres jego serwera. Poświadczenie runnera AnsibleForms zawiera jego `RTE_TOKEN` i jego adres, chyba że jest w trybie wychodzącym. **Projekt** dla Semaphore, Rundeck i Jenkins |
| Formularze | Formularze, które na nim działają, i w jaki sposób: **Wskazuje go** lub **Jako domyślny runner**. Wiersz otwiera formularz |
| Zadania | Ostatnie 100 zadań, które na nim działały, z ich statusem, startem, końcem i czasem trwania. Wiersz otwiera zadanie |

Każda karta ma własny adres, np. `/settings/runners/<id>/rte` dla Ustawień, więc link lub zakładka ją otwiera. Runner bez danej karty otwiera się na Szczegóły.

**Nazwa** to nazwa, którą runner się loguje, czyli jego `RTE_NAME`. Po zmianie nazwy tutaj ustaw `RTE_NAME` na nową nazwę tam, gdzie działa runner, i zrestartuj go, w przeciwnym razie runner z `CONTROLLER_URL` prosi o dołączenie jako nowy, pod starą nazwą. Zmień też `runner:` w formularzach, które go wskazują. Od wersji 7.14.0 zadania, które wykonał, przechodzą na nową nazwę; do wersji 7.13 zachowują starą.

**Typ** i **Tryb** są tylko do odczytu: runner zachowuje swój typ, a jego tryb to ten, z którym dołączył. **Wersja** to wydanie runnera AnsibleForms, kreska, dopóki się nie połączy; dla innego produktu to wersja odczytana przy ostatnim teście połączenia.

**Połączenie** to plakietka, **Połączony** lub **Niepołączony**. Po najechaniu **Połączony** pokazuje węzeł kontrolera, który trzyma jego gniazdo, wydanie runnera i ile jego zadań działa. **Niepołączony** oznacza, że żaden węzeł kontrolera nie trzyma do niego gniazda: sprawdź, czy runner działa, jego adres lub `CONTROLLER_URL` oraz jego token.

Oba przełączniki karty Szczegóły są polami jak inne, zapisywanymi przez **Zapisz**. **Domyślne** ustawia runner jako domyślny dla jego typu; wyłącza się go, ustawiając inny runner jako domyślny. **Włączony** włącza lub wyłącza runner: wyłączony nie dostaje żadnych zadań, także jako domyślny dla swojego typu (zobacz [Domyślny i Włączony](list.html#default-and-enabled)).

Runner, który poprosił o dołączenie, otwiera się z żółtym polem, **Ten runner poprosił o dołączenie**, z jego odciskiem i tym, co o sobie podał, oraz z **Zatwierdź** i **Odrzuć** (zobacz [Zatwierdzanie runnera](list.html#approving-a-runner)). Runner z [config seeda](../seed/) informuje o tym u góry swojej strony i jest tylko do odczytu. Bez roli **admin** strona każdego runnera jest tylko do odczytu.

---

## Karta Ustawienia

Karta Ustawienia pozwala zarządzać runnerem AnsibleForms z kontrolera, bez edytowania jego środowiska tam, gdzie działa.

**Ustawienia.** Runner w trybie wychodzącym lub przychodzącym ma cztery ustawienia, domyślnie puste:

| Ustawienie | Odpowiada | Co robi |
|---|---|---|
| Maks. równoczesnych zadań | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Ile playbooków uruchamia naraz, domyślnie `10`, a najwyżej `10000`; `0` oznacza brak limitu |
| Pamięć podręczna plików | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Ile plików zadań wysłanych przez kontroler przechowuje, w MB, domyślnie `1024`, a najwyżej `1048576`; `0` nie przechowuje żadnych |
| Czas oczekiwania przy zatrzymaniu | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Jak długo zatrzymywany [runner Node](../rte/run.html) czeka na swoje działające playbooki, domyślnie `25` sekund, a najwyżej `86400`. Runner AnsibleForms tego nie używa: kontenery jego zadań działają dalej, gdy się restartuje |
| Pliki zadań | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfer**: kontroler wysyła pliki zadania razem z zadaniem. **Lokalnie**: działa z własnych zamontowanych folderów |

**Która wartość wygrywa.** Wartość na stronie wygrywa z tą samą zmienną ustawioną na runnerze. Pole pozostawione puste używa własnej zmiennej runnera, a w przeciwnym razie wartości domyślnej. Pod każdym polem strona mówi, która to: **Zastępuje RTE_MAX_JOBS ustawioną na runnerze (3)** albo **Puste: runner używa własnej RTE_MAX_JOBS, 3**; tekst zastępczy pokazuje wartość, którą oznacza puste pole.

**Jak docierają do runnera.** Ustawienia są przechowywane razem z runnerem w bazie danych kontrolera. Kontroler wysyła je przez gniazdo runnera, gdy się on połączy i przy każdym ich zapisaniu, a runner od razu je stosuje: mniejsza pamięć podręczna jest przycinana, nowy limit liczy się od następnego zadania. Runner trzyma je tylko w pamięci i nie zapisuje żadnego pliku: po restarcie dostaje je ponownie przy połączeniu, przed pierwszym zadaniem.

Runner Node w trybie bazy danych (przestarzałym) nie ma gniazda: odczytuje te ustawienia z własnych zmiennych, o czym informuje karta.

**Obraz domyślny.** Od wersji 7.9.0 podłączony [runner](../rte/runner/), który uruchamia każde zadanie w osobnym kontenerze, ma na tej karcie **Obraz domyślny**: obraz, w którym działają jego zadania, gdy ich formularz żadnego nie wskazuje. Oferuje `rte-full`, `rte-core` i środowiska wykonawcze Projektanta z udanym buildem. Przy **Własny obraz (RTE_IMAGE)** zadania działają w `RTE_IMAGE` runnera. Formularz wskazuje własny przez `executionEnvironment` (zobacz [Środowisko wykonawcze](../forms/ansible.html#its-execution-environment)). Runner Node uruchamia każde zadanie we własnym obrazie, więc jego karta nie ma takiego pola.

**Obraz.** Obraz wybrany przy dodawaniu runnera w interfejsie, z którego uruchamia się jego kontener, z przyciskiem do skopiowania. To notatka: to, co uruchamia runner, zmienia się tam, gdzie on działa.

---

## Testuj połączenie

Przyciski w prawym górnym rogu działają na runnerze w zapisanej postaci. Obok **Zapisz** są **Testuj połączenie** i **Usuń**, a na karcie Poświadczenia **Dodaj poświadczenie**, które tworzy poświadczenie typu runnera i je wybiera. Token ani hasło po zapisaniu nigdy nie są już pokazywane: zmieniaj je w poświadczeniu.

**Testuj połączenie** sprawdza, czy runner odpowiada i akceptuje swój token lub login, i mówi o tym w komunikacie: **Połączenie z runnerem działa poprawnie** albo dlaczego się nie udało. Dla runnera AnsibleForms komunikat podaje też jego wydanie i węzeł kontrolera, który trzyma jego gniazdo, a dla runnera Node jego wersję ansible-core. Nie uruchamia żadnego zadania. Dla runnera AnsibleForms sprawdza też kontrakt, którym mówi runner (zobacz [Kontrakt](../rte/images.html#the-contract)):

| Tryb | Co odczytuje test | Kiedy się nie udaje |
|---|---|---|
| Wychodzący lub przychodzący | Kto trzyma jego gniazdo, według zapisu każdego węzła kontrolera, i co runner podał przy połączeniu. Niczego nie wywołuje | Żaden węzeł kontrolera nie trzyma do niego gniazda: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, a dla przychodzącego *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Albo runner mówi innym kontraktem niż 3 |
| Baza danych (przestarzały) | `/rte/v1/health` runnera, wywoływane z jego tokenem | Runner nie odpowiada pod swoim adresem, odrzuca token lub mówi innym kontraktem niż 2 |

Od wersji 7.14.0 test kończy się niepowodzeniem także dla runnera, który jest połączony, ale nie może używać swojego silnika (Docker, Podman lub Kubernetes), na przykład z niewłaściwym `ENGINE_SOCKET_GID`, i podaje przyczynę: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. Strona **Stan** pokazuje wtedy dla niego **cannot run jobs**. Sam runner musi mieć wersję 7.14.0 lub nowszą: starszy tego nie zgłasza, a jego test daje wynik OK.

Plakietka **Połączenie** na karcie Szczegóły pokazuje stan gniazda bez testu: runner, który nie może używać swojego silnika, jest tam **Połączony**.
