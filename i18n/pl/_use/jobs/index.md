---
layout: default
title: "Zadania"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Zadania
{: .no_toc }

Śledzenie, przerywanie, ponowne uruchamianie, zatwierdzanie i usuwanie zadań, które uruchamiają twoje formularze
{: .fs-6 .fw-300 }

---

Dla każdego, kto uruchamia formularze: czym jest zadanie, gdzie je znaleźć i kto może je widzieć.

---

## Czym jest zadanie

Zadanie to jedno uruchomienie formularza: AnsibleForms rejestruje je wraz ze stanem, extravars i wynikiem, gdy tylko formularz zostanie wysłany. Każde zadanie przechowuje:

* **formularz**, który uruchomiło, i **użytkownika**, który je uruchomił (z typem użytkownika, np. `local` lub `ldap`);
* swój [**typ zadania**](types.html) i [**stan**](statuses.html) oraz **czas rozpoczęcia** i **czas zakończenia**;
* swój **wynik**, extravars i poświadczenia, z którymi działało, oraz wartości pól wprowadzone w formularzu.

Formularz wieloetapowy tworzy jedno zadanie dla formularza i po jednym zadaniu na każdy krok. Kroki są powiązane z zadaniem głównym i wyświetlane pod nim.

Tymi samymi zadaniami można uruchamiać, śledzić i zarządzać przez [REST API](../api/jobs.html).

---

## Strona Zadania

Link **Zadania** w nagłówku otwiera listę wszystkich zadań, od najnowszych (`/jobs/all`). Strona i jej link są widoczne dla użytkowników, których rola ustawia [opcję roli](../repositories/role-options.html) `showJobs`.

![Lista zadań](../assets/screenshots/job-log.jpg)

Lewe menu porządkuje zadania w czasie, z liczbą zadań przy każdej pozycji; pozycja stanu filtruje listę według tego stanu:

| Sekcja | Pozycja menu | Pokazuje |
|---|---|---|
| **Przeszłe** | **Zakończone powodzeniem** | Zadania o stanie `success` |
|  | **Wymaga uwagi** | Zadania o stanie `warning`, od wersji 7.8.0 (zobacz [Zadanie wymagające uwagi](statuses.html#a-job-that-needs-attention)) |
| | **Nieudane** | Zadania o stanie `failed` |
| | **Przerwane** | Zadania o stanie `aborted` |
| | **Odrzucone** | Zadania o stanie `rejected` |
| | **Porzucone** | Zadania o stanie `abandoned` |
| **Bieżące** | **Uruchomione** | Zadania o stanie `running` |
| | **Wstrzymane** | Zadania o stanie `paused`, od wersji 7.10.0 (zobacz [Wstrzymywanie zadań](pausing.html)) |
|  | **Oczekuje na zatwierdzenie** | Zadania o stanie `approve` |
| **Przyszłe** | **Zaplanowane** | Strona [Harmonogramy](schedules.html) (opcja roli `allowScheduledJobs`) |
| | **Zapisane** | Strona [Zapisane zadania](stored-jobs.html) (opcja roli `allowStoredJobs`) |
| | **System** | Strona [Procesy systemowe](system-tasks.html), od wersji 7.8.0 (opcja roli `showSettings`, administratorzy) |

Licznik wpisu w grupie **Bieżące** zmienia kolor na pomarańczowy, gdy jest w nim jakieś zadanie. Menu nie ma wpisu dla wszystkich zadań: pokazuje je link **Zadania** w nagłówku.

Nad tabelą, w wierszu tytułu:

* **pole wyszukiwania** zostawia zadania, których widoczne kolumny zawierają tekst (bez rozróżniania wielkości liter) lub których jeden z kroków ma go jako id albo cel;
* **Zaznacz wszystkie** zaznacza wszystkie zadania z listy, które możesz usunąć, oraz wstrzymane, które możesz wznowić lub przerwać, na wszystkich stronach, z uwzględnieniem wyszukiwania i filtrów, a **Wyczyść zaznaczenie** je odznacza;
* **Usuń** (z liczbą zaznaczonych zadań) usuwa razem zadania zaznaczone w pierwszej kolumnie;
* **Wznów** i **Przerwij**, od wersji 7.10.0, działają na wstrzymane zadania spośród zaznaczonych;
* **Kolumny** pokazuje lub ukrywa kolumny **ID**, **Formularz**, **Typ zadania**, **Czas rozpoczęcia**, **Czas zakończenia**, **Czas trwania**, **Stan** i **Uruchomione przez**; czas trwania działającego zadania rośnie na bieżąco;
* **Odśwież** przeładowuje listę.

Od wersji 7.14.0 lista zawiera każde przechowywane zadanie, odczytywane z serwera strona po stronie: jej wyszukiwanie, filtry i kolejność obejmują wszystkie, a nie tylko pokazaną stronę. Menu liczy każde zadanie, które możesz zobaczyć, bez względu na wyszukiwanie i filtry. Do wersji 7.13 lista, jej wyszukiwanie i liczniki menu obejmowały tylko najnowsze zadania, `1000`, chyba że `JOBS_LIST_SIZE` określało inaczej.

Kliknięcie nagłówka kolumny sortuje według niej. Od wersji 7.14.0 otwiera zamiast tego menu pod nagłówkiem, które sortuje listę w obu kierunkach i filtruje ją według tej kolumny:

* **tekst**: pole wyszukiwania i pole wyboru dla każdej wartości, którą zostawiają wyszukiwanie i pozostałe filtry, z opcją **Zaznacz wszystko**;
* **liczby**: od i do, czas trwania w minutach;
* **daty**: od i do, każda wybierana w kalendarzu.

Niebieski lejek w nagłówku oznacza filtrowaną kolumnę, a **Wyczyść filtr** w jej menu usuwa filtr. Filtry kilku kolumn sumują się. Listy ustawień i stron rekordów mają takie same menu, podobnie jak [dziennik audytu](../observability/audit-log.html).

Zadanie wieloetapowe ma tuż przed formularzem strzałkę, która rozwija jego kroki; kliknięcie pozostałej części wiersza otwiera zadanie albo jego przegląd, gdy czeka na twoje zatwierdzenie.

---

## Dzwonek

Dzwonek w nagłówku, i to, co liczy, opisano w [W aplikacji](../notifications/in-the-app.html#the-bell).

---

## Kto widzi które zadania

Zadania widoczne dla użytkownika zależą od jego ról:

| Użytkownik | Widzi |
|---|---|
| Administrator (rola `admin`) | Każde zadanie |
| Opcja roli `showAllJobLogs` | Każde zadanie |
| Opcja roli `manageAllJobs` (od 7.3.0) | Każde zadanie i może je przerwać, usunąć i uruchomić ponownie; od 7.14.0 nie może przerwać zadania formularza z `abortable: false` |
| Każdy inny użytkownik | Własne zadania oraz zadania czekające na zatwierdzenie, którego mogą udzielić: przez swoją rolę, a od wersji 7.12.0 także przez grupę, jako użytkownik lub jako [delegat](../profile/approvals/delegating.html) |

Do wersji 7.2 każdy użytkownik mógł otworzyć dowolne zadanie czekające na zatwierdzenie, łącznie z jego extravars i wynikiem; od wersji 7.3.0 mogą to tylko jego właściciel i zatwierdzający. Widzenie zadania nie daje prawa do każdej akcji na nim: przerwanie, usunięcie i ponowne uruchomienie zadania innego użytkownika wymaga administratora lub `manageAllJobs`, a `showAllJobLogs` tylko pokazuje zadania. Od wersji 7.14.0 zadania formularza z `abortable: false` przerywa tylko administrator. Usuwanie wymaga też `allowJobDeletion`, a ponowne uruchamianie `allowJobRelaunch`.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Stany zadań](statuses.html) | Każdy stan, jaki może mieć zadanie, i co można z nim wtedy zrobić |
| [Typy zadań](types.html) | Rodzaje zadań i co każdy z nich uruchamia |
| [Śledzenie zadania](following.html) | Wynik na żywo, extravars, filtry i pobieranie |
| [Akcje na zadaniach](actions.html) | Uruchamianie, przerywanie, ponowne uruchamianie, zatwierdzanie lub odrzucanie i usuwanie zadania |
| [Wstrzymywanie zadań](pausing.html) | Zatrzymaj działające zadanie między dwoma krokami i pozwól mu działać dalej później |

Powiązane strony:

| Strona | Czego dotyczy |
|---|---|
| [Harmonogramy](schedules.html) | Uruchamianie formularza później, według crona lub reguły rrule, i zarządzanie wszystkimi harmonogramami |
| [Zapisane zadania](stored-jobs.html) | Przechowywanie danych formularza, aby wczytać je później |
| [Czyszczenie](cleanup.html) | Zadania przerwane przez restart i jak długo przechowywane są zakończone zadania |
| [Procesy systemowe](system-tasks.html) | Procesy konserwacji, które AnsibleForms uruchamia sam, i kiedy działają |
