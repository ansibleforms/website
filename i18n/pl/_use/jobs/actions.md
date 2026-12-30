---
layout: default
title: "Akcje na zadaniach"
parent: "Zadania"
nav_order: 4
translated_from: 9acb0180b32f743a682431307259023dc8686b28
---

# Akcje na zadaniach
{: .no_toc }

Uruchamianie, przerywanie, ponowne uruchamianie, zatwierdzanie lub odrzucanie i usuwanie zadania
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Uruchamianie zadania

Każde zadanie zaczyna się od formularza. Otwórz go ze strony **Formularze**, wypełnij pola i naciśnij **Wyślij** (krok po kroku na stronie [Uruchamianie formularza](../launching-a-form.html)):

1. Formularz jest walidowany w przeglądarce, a wartości pól są wysyłane do serwera.
2. Serwer tworzy zadanie i zwraca jego numer; uruchamiają się akcje [`onSubmit`](../forms/job-status-action.html) formularza.
3. Wynik zadania pojawia się pod formularzem i odświeża się co dwie sekundy, aż zadanie się zakończy.

Zadanie pojawia się też na stronie **Zadania**, gdzie możesz je później śledzić.

### Kto może uruchomić formularz

Formularz jest wyświetlany i można go uruchomić dla użytkowników, którzy mają jedną z [ról](../repositories/roles.html) z jego listy `roles`. Rola `default`, którą ma każdy użytkownik, udostępnia formularz każdemu, kto może się zalogować.

### Przed wysłaniem

Pasek nad polami oferuje kilka narzędzi, każde widoczne tylko wtedy, gdy pozwala na to twoja rola:

| Przycisk | Co robi | Opcja roli |
|---|---|---|
| **Historia** | Pokazuje, ile zwykle trwa formularz, jak często kończy się sukcesem i jego ostatnie uruchomienia, od wersji 7.14.0 (zobacz [Historia formularza](#form-history)) | brak |
| **Extravars** | Podgląd extravars, które otrzyma zadanie, w trakcie wypełniania pól | `showExtravars` |
| **verbose** | Uruchamia zadanie w trybie verbose | `allowVerboseMode` |
| **check mode** | Uruchamia zadanie próbnie, od wersji 7.13.0 (zobacz [Tryb check](#check-mode)) | `allowCheckMode` |
| **Wczytaj z zapisanych** | Wypełnia pola z [zapisanego zadania](stored-jobs.html) | `allowStoredJobs` |
| **Przeładuj** | Ponownie ładuje formularz z wartościami domyślnymi | brak |

### Historia formularza

Od wersji 7.14.0 przycisk **Historia**, obok **Ulubiony**, otwiera kartę, która mówi, jak przebiegały uruchomienia formularza:

* **Zwykle trwa**: mediana czasu jego ostatnich 50 udanych uruchomień, pokazywana od pierwszego. Czas, w którym uruchomienie było wstrzymane lub czekało na zatwierdzenie, się nie liczy, a workflow z własnymi zatwierdzeniami jest pomijany.
* **Skuteczność**: ile jego uruchomień się udało, w ciągu dni, przez które zadania są przechowywane ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Ostatnie uruchomienia**: ostatnie pięć, które możesz zobaczyć, każde prowadzi do swojego zadania, a **Zobacz wszystkie uruchomienia w Zadaniach** pokazuje pozostałe. Rola bez `showJobs` ich nie widzi.

Obie wartości liczą uruchomienia wszystkich użytkowników, bez podawania nazw, i pomijają te w [trybie check](#check-mode).

### Tryb check

Od wersji 7.13.0 przełącznik **check mode**, na prawo od **verbose**, uruchamia formularz próbnie: nic nie jest zmieniane, a wynik pokazuje diff tego, co by się zmieniło.

* **Gdzie działa**: dla **Wyślij**, **Uruchom później (jednorazowo)** i **Harmonogram (cykliczny)**, gdzie każde uruchomienie harmonogramu jest wtedy próbne. Próbny jest też każdy krok multistep i każdy węzeł workflow, ale węzeł projektu i tak aktualizuje swoje repozytorium.
* **Gdzie nie działa**: przełącznik jest wyłączony, z przyczyną w podpowiedzi, dla Rundeck i Jenkins, szablonów workflow AWX, szablonów AWX bez **Prompt on launch** dla typu zadania oraz szablonów Semaphore innych niż Ansible. Uruchomienie próbne, o które mimo to poproszono, zostaje odrzucone lub kończy się błędem; nigdy nie staje się rzeczywistym uruchomieniem.
* **Gdy decyduje formularz**: formularz z `check: true` lub polem `__check__` nie pokazuje przełącznika.
* **Jak je rozpoznać**: strona zadania pokazuje plakietkę **Tryb check**, a lista zadań dodaje `(check)` do typu zadania.

### Wybory przy uruchamianiu

Formularz może pozwolić użytkownikom wybrać niektóre opcje Ansible przy uruchamianiu, deklarując pole o zastrzeżonej nazwie. Wartość pola nadpisuje wtedy własne ustawienie formularza:

| Nazwa pola | Nadpisuje | Typowy typ pola |
|---|---|---|
| `__check__` | Tryb check, uruchomienie próbne, które niczego nie zmienia | `checkbox` |
| `__diff__` | Tryb diff, który pokazuje, co by się zmieniło | `checkbox` |
| `__limit__` | Hosty, na których działa playbook | `text` lub `enum` |
| `__tags__` | Tagi do uruchomienia | `text` lub `enum` |
| `__inventory__` | Inwentarz | `enum` |
| `__playbook__`, `__template__` | Playbook lub szablon AWX / AAP | `enum` |

Na przykład formularz, który oferuje uruchomienie próbne i ograniczenie hostów:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

Serwer akceptuje te nazwy tylko z formularza, który deklaruje je jako pola, więc uruchomienie przez API nie może dodać ich samodzielnie. Nadpisywane przez nie właściwości opisano przy [Formularzach Ansible](../forms/ansible.html) i [Formularzach AWX](../forms/awx.html). Od wersji 7.13.0 wyjątkiem jest `__check__: true`: w formularzu bez tego pola prosi o [tryb check](#check-mode).

### Co może zatrzymać uruchomienie

Uruchomienie nie zawsze od razu staje się działającym zadaniem:

* **Nieprawidłowe pola** : formularz nie zostaje wysłany, a każde pole, które nie przeszło walidacji, pokazuje przyczynę. Z [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid) przycisk **Wyślij** jest wyłączony, dopóki nie będą prawidłowe (od wersji 7.13.0).
* **Weryfikacja uruchomienia** : gdy [weryfikacja uruchomienia](../launch-validation/) jest ustawiona na `enforce`, serwer ponownie sprawdza wartości i odrzuca uruchomienie, które łamie reguły formularza.
* **Zatwierdzenie** : formularz z [punktem zatwierdzenia](../forms/approval.html) tworzy zadanie, które następnie czeka w stanie `approve`; zobacz [Zatwierdzanie lub odrzucanie zadania](#approve-or-reject-a-job).

Gdy zadanie się kończy, [powiadomienia](../notifications/jobs.html) formularza wysyłają swoje e-maile i wiadomości na kanały, a jego akcje stanu zadania się uruchamiają.

### Inne sposoby uruchomienia zadania

Formularz może też uruchomić zadanie bez naciskania **Wyślij** przez człowieka:

| Uruchamiane przez | Jak | Strona |
|---|---|---|
| Uruchomienie później lub harmonogram cron | **Uruchom później (jednorazowo)** lub **Harmonogram (cykliczny)** obok **Wyślij** | [Harmonogramy](schedules.html) |
| Skrypt lub potok | `POST /api/v2/job` z tokenem API | [Zadania w REST API](../api/jobs.html) |
| Agent AI | Narzędzie `launch_job` serwera MCP | [Narzędzia MCP](../mcp/tools.html) |
| Rozmowa | Asystent czatu wypełnia formularz i go uruchamia | [Asystent czatu](../chat/) |
| Wcześniejsze zadanie | **Uruchom ponownie**, poniżej | [Ponowne uruchamianie zadania](#relaunch-a-job) |

---

## Przerywanie zadania

**Przerwij** w menu wiersza (⋮) listy lub **Przerwij zadanie** na stronie zadania zatrzymuje zadanie o stanie `running` lub `paused`, a od wersji 7.14.0 także workflow czekający w jednym ze swoich węzłów zatwierdzenia. Po potwierdzeniu AnsibleForms oznacza zadanie do przerwania:

* **Playbook**: [runner AnsibleForms](../rte/runner/) zatrzymuje kontener zadania, a runner Node proces playbooka z jego forkami, i zadanie kończy się jako `aborted` (`Playbook was aborted by the operator`). Zadanie, które wciąż czeka na runner, jest przerywane, zanim się uruchomi.
* **Zadanie szablonu** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms prosi runner o anulowanie lub zatrzymanie zadania, a zadanie kończy się jako `aborted`. Gdy runner odmawia, wynik pokazuje `Abort request denied`, a po nim `reverting abort request`, i zadanie działa dalej. Build Jenkins, który wciąż jest w kolejce, zostaje z niej usunięty.
* **`workflow`**: działające zadania węzłów są przerywane i nic więcej się nie uruchamia (zobacz [Uruchamianie workflow](../workflows/running.html#abort)).
* **`multistep`**: krok, który działa, też jest przerywany, kroki, które jeszcze się nie zaczęły, są pomijane (`skipping: [Abort is requested]`), a zadanie główne kończy się jako `aborted`.

Możesz przerywać własne zadania; administrator lub, od wersji 7.3.0, użytkownik, którego rola ustawia `manageAllJobs`, może przerwać dowolne zadanie. `showAllJobLogs` pozwala użytkownikowi widzieć zadania innych użytkowników, ale nie przerywać ich.

Formularz z `abortable: false` nie pozwala przerywać swoich zadań. Od wersji 7.14.0 obowiązuje to wszędzie i wszystkich oprócz admina: nikt inny nie ma przycisku **Przerwij**, a API odrzuca przerwanie z `403`, także dla roli z `manageAllJobs`. Do wersji 7.13 ukrywało tylko przycisk na stronie samego formularza. Decyduje formularz w obecnej postaci, także dla działającego zadania, a zadania formularza usuniętego lub o zmienionej nazwie przerywa się jak zwykle. [Limit czasu wstrzymanego zadania](pausing.html#the-pause-time-limit) nadal obowiązuje.

---

## Ponowne uruchamianie zadania

**Uruchom ponownie** w menu wiersza (⋮) listy lub **Uruchom zadanie ponownie** na stronie zadania uruchamia nowe zadanie na podstawie zakończonego. Jest dostępne dla każdego zadania, które nie ma stanu `running` ani `paused` i nie czeka na zatwierdzenie, dla użytkowników, których rola ustawia opcję roli `allowJobRelaunch`. Na stronie zadania **Uruchom zadanie ponownie** jest zwykłym przyciskiem albo przyciskiem dzielonym ze strzałką, jak **Wyślij** formularza, gdy zadanie oferuje drugi wybór: [na jego nieudanych hostach](#relaunch-on-the-failed-hosts) lub [od jego nieudanego węzła](#relaunch-from-the-failed-node). Jego główna część to zawsze pełne ponowne uruchomienie, a menu wiersza listy oferuje tylko pełne ponowne uruchomienie.

Okno dialogowe oferuje:

* **Uruchom ponownie**: uruchamia zadanie ponownie z wartościami, z którymi działało, jako nowe zadanie w twoim imieniu.
* **Tryb szczegółowy (verbose)**: uruchamia ponownie w trybie verbose; widoczne przy opcji roli `allowVerboseMode`.
* **Edytuj wartości przed ponownym uruchomieniem**, a potem **Edytuj i uruchom ponownie**: otwiera formularz wstępnie wypełniony wartościami zadania, abyś mógł je zmienić przed wysłaniem.

Od wersji 7.13.0 zadanie, które działało w [trybie check](#check-mode), jest też ponownie uruchamiane próbnie, a **Edytuj i uruchom ponownie** otwiera formularz z włączonym **check mode**: wyłącz go tam, aby uruchomić formularz naprawdę.

Budowanie środowiska wykonawczego uruchamia się ponownie tylko ze strony jego zadania i wymaga zamiast tego opcji roli `allowRteBuild`.

Ponowne uruchomienie wymaga też, aby formularz na nie pozwalał (`allowRelaunch`, domyślnie true), a zadanie było **twoje własne**, chyba że jesteś administratorem lub, od wersji 7.3.0, masz `manageAllJobs`; `showAllJobLogs`, które do wersji 7.2 pozwalało ponownie uruchamiać dowolne zadanie, już tego nie robi. Od wersji 7.12.0 przycisk jest wyszarzony, gdy formularz na to nie pozwala, już nie istnieje lub nie masz do niego dostępu, i mówi o tym po najechaniu. Jak ponowne uruchomienie jest sprawdzane względem reguł formularza i dlaczego formularz z polem hasła może je odrzucić, opisano w [Ponowne uruchamianie](../launch-validation/relaunching.html).

### Ponowne uruchomienie na nieudanych hostach

Od wersji 7.7.0 zadanie, które nie powiodło się na części swoich hostów, może zostać uruchomione ponownie tylko na tych hostach, bez ruszania pozostałych.

Strzałka **Uruchom zadanie ponownie** oferuje wtedy **Na wszystkich hostach**, pełne ponowne uruchomienie, oraz **Na nieudanych hostach (N)**, gdzie N to hosty, na których zadanie nie powiodło się lub których nie dało się osiągnąć. Jest dostępne dla zakończonego zadania tych rodzajów:

| Zadanie | Jego nieudane hosty pochodzą z | Ponowienie |
|---|---|---|
| Playbook na runnerze AnsibleForms | Podsumowania jego [zdarzeń](following.html#recorded-events), w przeciwnym razie `PLAY RECAP` jego wyniku | Nowe zadanie, ograniczone do tych hostów |
| Szablon zadania na AWX, AAP lub Ascender | Podsumowania hostów zadania na tym runnerze | Własne ponowne uruchomienie produktu na nieudanych hostach, na runnerze, na którym działało zadanie |

Zadanie, które działało na jednym hoście albo nie powiodło się na każdym hoście, zachowuje zwykły przycisk: ponowienie jego nieudanych hostów byłoby pełnym ponownym uruchomieniem. Błąd przepuszczony przez `ignore_errors` lub obsłużony przez `rescue` się nie liczy. Zadania Jenkins, Semaphore i Rundeck, zadania workflow i wieloetapowe oraz zadania węzłów workflow nie są ponawiane na nieudanych hostach.

Ponowienie to nowe zadanie z tymi samymi wartościami co zadanie, z którego pochodzi:

* **Hosty**: tylko nieudane hosty, w obrębie własnego limitu zadania; ponowienie ponowienia zostaje w obrębie hostów poprzedniego.
* **Sprawdzenia**: to samo zatwierdzenie, weryfikacja uruchomienia i uprawnienia co pełne ponowne uruchomienie.
* **Okno dialogowe**: wymienia hosty przed potwierdzeniem, bez **Edytuj wartości przed ponownym uruchomieniem**.
* **Strona zadania**: **ponowienie** prowadzi do zadania, **uruchomione ponownie od** pokazuje **nieudane hosty**, a **ponownie uruchomione hosty** podaje ich liczbę; najedź, aby odczytać ich nazwy.
* **Wynik**: zaczyna się od wiersza takiego jak `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

Nieudany host, którego nazwę Ansible odczytałby jako wzorzec, na przykład z `*`, `~` lub `[`, zostaje pominięty w ponowieniu, a wynik informuje o tym w wierszu `[WARNING]`. Na runnerze AnsibleForms hosty trafiają do `ansible-playbook` jako plik limitu, jeden host w wierszu, więc nazwa hosta z przecinkiem lub dwukropkiem pozostaje jednym hostem.

### Ponowne uruchomienie od nieudanego węzła

Od wersji 7.7.0 zadanie workflow, które się nie powiodło, może zostać uruchomione ponownie od nieudanego węzła, z zachowaniem tego, co zrobiły węzły przed nim.

Strzałka **Uruchom zadanie ponownie** oferuje wtedy **Od pierwszego węzła**, pełne ponowne uruchomienie, oraz **Od nieudanego węzła**. Zadania workflow, które to oferują:

| Zadanie workflow | Od nieudanego węzła |
|---|---|
| [Workflow](../workflows/) AnsibleForms | Węzły zakończone sukcesem są przenoszone, a przebieg zaczyna się od nieudanego węzła (lub węzłów) |
| Zadanie workflow Ascender | Własne ponowne uruchomienie nieudanych węzłów przez Ascender, na runnerze, na którym działało zadanie |
| Zadanie workflow AWX lub AAP | Niedostępne: tylko pełne ponowne uruchomienie |
| Zadanie [wieloetapowe](../forms/multistep.html) (przestarzałe) | Niedostępne: tylko pełne ponowne uruchomienie |

Nowe zadanie przechodzi to samo zatwierdzenie, weryfikację uruchomienia i uprawnienia co pełne ponowne uruchomienie, a jego strona pokazuje zadanie, którego jest to **ponowienie**, **Węzeł z błędem** jako **uruchomione ponownie od** oraz jego **oczekujące węzły**. Kiedy workflow AnsibleForms to oferuje i co jest przenoszone, opisano w [Uruchamianie workflow](../workflows/running.html#relaunch-from-the-failed-node).

### Ponowne uruchomienie ze wstępnie wypełnionymi danymi

**Edytuj i uruchom ponownie** otwiera formularz z parametrem URL `prefillJobId`, którego możesz też użyć we własnym linku:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

Formularz ładuje wartości pól zapisane z zadaniem `61` i pokazuje `Formularz wypełniono danymi z poprzedniego zadania #61`. Wysłanie go uruchamia nowe zadanie, sprawdzane jak każde inne uruchomienie. Wstępne wypełnianie podlega tym samym zasadom co ponowne uruchomienie:

* **Pola haseł nigdy nie są zapisywane**, więc nigdy nie są wstępnie wypełniane: wpisz je ponownie. Stałe również nie są zapisywane.
* Wymagana jest opcja roli `allowJobRelaunch`, a zadanie musi być twoje (albo jesteś administratorem lub masz `manageAllJobs`).
* Formularza z `allowRelaunch: false` nie można uruchomić ponownie ani wstępnie wypełnić:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

Zadania sprzed wprowadzenia zapisywania wartości pól nie można wstępnie wypełnić, a formularz pokazuje zamiast tego błąd:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Zatwierdzanie lub odrzucanie zadania

Zadanie z [punktem zatwierdzenia](../forms/approval.html) zatrzymuje się w stanie `approve` i czeka. Od wersji 7.3.0 na liście mają je tylko osoba, która je uruchomiła, jego zatwierdzający i użytkownicy, którzy mogą widzieć wszystkie zadania.

Odpowiada się na nie przez **Rozpatrz zatwierdzenie**: kliknij wiersz zadania, użyj jego menu lub przycisku na stronie zadania. Opcja jest dostępna dla administratorów i zatwierdzających zadania: ról, które wskazuje zatwierdzenie, a od wersji 7.12.0 także jego grup, użytkowników i ich [delegatów](../profile/approvals/delegating.html). Okno pokazuje wiadomość zatwierdzenia z wypełnionymi wartościami zadania, formularz, ID zadania, kto i kiedy je uruchomił oraz, gdy ma to zastosowanie, dotychczasowe zatwierdzenia i termin wygaśnięcia.

* **Zatwierdź**: zadanie jest kontynuowane, a jego stan wraca do `running`, chyba że potrzebuje jeszcze innych zatwierdzających lub ma następny etap.
* **Odrzuć**: zadanie kończy się jako `rejected`, a jego wynik zapisuje `rejected by <username>`. W [workflow](../workflows/running.html#approvals) błędem kończy się tylko węzeł zatwierdzenia, a workflow działa dalej.

Od wersji 7.12.0 możesz dodać komentarz i odpowiedzieć ze Slacka albo z wiadomości w Teams, Telegramie lub poczcie: zobacz [Odpowiadanie na prośbę o zatwierdzenie](../profile/approvals/answering.html), gdzie opisano też, kto nie może zatwierdzić własnego zadania.

Zadania czekającego na zatwierdzenie nie można uruchomić ponownie ani usunąć ze strony Zadania; najpierw je zatwierdź lub odrzuć.

---

## Usuwanie zadania

**Usuń** w menu wiersza (⋮) listy lub **Usuń zadanie** na stronie zadania usuwa zadanie wraz z jego wynikiem po potwierdzeniu. Usunięcie zadania wieloetapowego usuwa też jego kroki. Aby usunąć kilka zadań naraz, zaznacz je w pierwszej kolumnie listy i kliknij **Usuń (n)** nad nią. Możesz usuwać własne zadania. Administratorzy i, od wersji 7.3.0, użytkownicy z opcją roli `manageAllJobs` mogą usunąć dowolne zadanie; `showAllJobLogs` już na to nie pozwala. Rola, która ustawia `allowJobDeletion: false`, nie usuwa żadnego zadania, nawet własnego, więc historia zadań pozostaje kompletna. Na stronie zadania przycisk jest ukryty, gdy zadanie działa lub jest przerywane (z wyjątkiem administratorów i `manageAllJobs`) oraz gdy czeka na zatwierdzenie; na liście pozycja menu i pole wyboru są wyszarzone dla zadania, którego nie możesz usunąć.
