---
layout: default
title: Zadania
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: cb77eb500e01b9b74f09797e0a0f0908211abafd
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
* swój **typ zadania** i **stan** oraz **czas rozpoczęcia** i **czas zakończenia**;
* swój **wynik**, extravars i poświadczenia, z którymi działało, oraz wartości pól wprowadzone w formularzu.

Formularz wieloetapowy tworzy jedno zadanie dla formularza i po jednym zadaniu na każdy krok. Kroki są powiązane z zadaniem głównym i wyświetlane pod nim.

Tymi samymi zadaniami można uruchamiać, śledzić i zarządzać przez [REST API](../api/jobs.html).

---

## Strona Zadania

Link **Zadania** w nagłówku otwiera listę wszystkich zadań, od najnowszych (`/jobs/all`). Strona i jej link są widoczne dla użytkowników, których rola ustawia [opcję roli](../repositories/roles.html#role-options) `showJobs`.

![Lista zadań](../assets/screenshots/job-log.jpg)

Lewe menu porządkuje zadania w czasie, z liczbą zadań przy każdej pozycji; pozycja stanu filtruje listę według tego stanu:

| Sekcja | Pozycja menu | Pokazuje |
|---|---|---|
| **Przeszłe** | **Zakończone powodzeniem** | Zadania o stanie `success` |
| | **Nieudane** | Zadania o stanie `failed` |
| | **Przerwane** | Zadania o stanie `aborted` |
| | **Odrzucone** | Zadania o stanie `rejected` |
| | **Porzucone** | Zadania o stanie `abandoned` |
| **Bieżące** | **Uruchomione** | Zadania o stanie `running` |
| | **Wstrzymane** | Zadania o stanie `paused`, od wersji 7.10.0 (zobacz [Wstrzymywanie zadań](pausing.html)) |
| | **Oczekuje na zatwierdzenie** | Zadania o stanie `approve`; licznik zmienia kolor na pomarańczowy, gdy któreś czeka |
| **Przyszłe** | **Zaplanowane** | Strona [Harmonogramy](schedules.html) (opcja roli `allowScheduledJobs`) |
| | **Zapisane** | Strona [Zapisane zadania](stored-jobs.html) (opcja roli `allowStoredJobs`) |
| | **System** | Strona [Procesy systemowe](system-tasks.html), od wersji 7.8.0 (opcja roli `showSettings`, administratorzy) |

Menu nie ma pozycji dla wszystkich zadań: link **Zadania** w nagłówku pokazuje je wszystkie, łącznie z zadaniami `warning`.

Nad tabelą, w wierszu tytułu:

* **pole wyszukiwania** zostawia zadania, których widoczne kolumny zawierają tekst (bez rozróżniania wielkości liter) lub których jeden z kroków ma go jako id albo cel;
* **Usuń** (z liczbą zaznaczonych zadań) usuwa razem zadania zaznaczone w pierwszej kolumnie;
* **Kolumny** pokazuje lub ukrywa kolumny `id`, `form`, `job type`, `status`, `start time`, `end time`, `duration` i `user`; czas trwania działającego zadania odlicza się na bieżąco;
* **Odśwież** przeładowuje listę.

Lista ładuje najnowsze zadania, tyle, ile określa ustawienie [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (**Ustawienia > System > Ogólne**, karta **Zadania**, domyślnie `1000`); jej strony, wyszukiwanie i filtry obejmują te zadania.

Każdą kolumnę można sortować i każda ma własne pole filtra. Zadanie wieloetapowe ma strzałkę tuż przed swoim `form`, która rozwija jego kroki; kliknięcie w pozostałą część wiersza otwiera zadanie.

---

## Dzwonek

Od wersji 7.12.0 dzwonek w nagłówku zbiera to, co na ciebie czeka, z czerwonym licznikiem sumy.

Kliknięcie zawsze otwiera jego menu, które pokazuje tylko wiersze, w których coś czeka, każdy z pomarańczowym licznikiem, w tej kolejności:

| Wiersz | Liczy | Widoczny dla | Kliknięcie otwiera |
|---|---|---|---|
| **Wstrzymane zadania** | Wstrzymane zadania, które widzisz w **Wstrzymane**: wszystkie dla administratora lub roli z `showAllJobLogs` albo `manageAllJobs`, w przeciwnym razie twoje własne. Zadanie wieloetapowe liczy się raz, bez swoich kroków | Użytkownicy, którzy widzą stronę Zadania | **Zadania > Wstrzymane** |
| **Zadania czekające na zatwierdzenie** | Zadania czekające na zatwierdzenie, którego może udzielić jedna z twoich ról, wszystkie dla administratora | Użytkownicy, którzy widzą stronę Zadania | **Zadania > Oczekuje na zatwierdzenie** |
| **Runnery czekające na zatwierdzenie** | [Runnery, które poprosiły o dołączenie](../runners/list.html#approving-a-runner) | Role z `showSettings` lub `showConnectionsSettings` | **Połączenia > Runnery** |
| **Buildery czekające na zatwierdzenie** | [Buildery, które poprosiły o dołączenie](../rte/builder.html#joining-the-controller) | Te same | **Połączenia > Buildery** |
| **Repozytoria z nieudanym pull** | [Repozytoria](../repositories/adding.html#the-repositories-page), których ostatni pull się nie powiódł | Te same | **Połączenia > Repozytoria** |
| **Repozytoria z nieudanym push** | Repozytoria, których ostatni push się nie powiódł | Te same | **Połączenia > Repozytoria** |

Etykieta wiersza zależy od licznika: **Wstrzymane zadanie** dla jednego, **Wstrzymane zadania** lub **Wstrzymanych zadań** dla więcej, i tak w każdym wierszu.

Wiersz sam znika z menu, gdy jego przyczyna zostanie załatwiona: zadanie wznowione lub przerwane, zadanie, runner lub builder zatwierdzony lub odrzucony, kolejny pull lub push udany. Liczniki aktualizują się na żywo, bez przeładowania.

Gdy nic nie czeka, dzwonek nie pokazuje licznika, a jego menu pokazuje jeden szary wiersz ze znacznikiem, **Nic oczekującego**.

Do wersji 7.11 dzwonek liczył tylko zadania i runnery czekające na zatwierdzenie i otwierał ich listę, gdy czekał tylko jeden rodzaj.

---

## Kto widzi które zadania

Zadania widoczne dla użytkownika zależą od jego ról:

| Użytkownik | Widzi |
|---|---|
| Administrator (rola `admin`) | Każde zadanie |
| Opcja roli `showAllJobLogs` | Każde zadanie |
| Opcja roli `manageAllJobs` (od 7.3.0) | Każde zadanie i może je przerwać, usunąć i uruchomić ponownie |
| Każdy inny użytkownik | Własne zadania oraz zadania czekające na zatwierdzenie, które wskazuje jedną z jego ról |

Do wersji 7.2 każdy użytkownik mógł otworzyć dowolne zadanie czekające na zatwierdzenie, łącznie z jego extravars i wynikiem; od wersji 7.3.0 mogą to tylko jego właściciel i zatwierdzający. Widzenie zadania nie daje prawa do każdej akcji na nim: przerwanie, usunięcie i ponowne uruchomienie zadania innego użytkownika wymaga administratora lub `manageAllJobs`, a `showAllJobLogs` tylko pokazuje zadania. Usuwanie wymaga też `allowJobDeletion`, a ponowne uruchamianie `allowJobRelaunch`.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Stany i typy](statuses.html) | Każdy stan, jaki może mieć zadanie, i rodzaje zadań |
| [Śledzenie zadania](following.html) | Wynik na żywo, extravars, filtry i pobieranie |
| [Akcje na zadaniach](actions.html) | Uruchamianie, przerywanie, ponowne uruchamianie, zatwierdzanie lub odrzucanie i usuwanie zadania |
| [Wstrzymywanie zadań](pausing.html) | Zatrzymaj działające zadanie między dwoma krokami i pozwól mu działać dalej później |
| [Harmonogramy](schedules.html) | Uruchamianie formularza później, według crona lub reguły rrule, i zarządzanie wszystkimi harmonogramami |
| [Zapisane zadania](stored-jobs.html) | Przechowywanie danych formularza, aby wczytać je później |
| [Czyszczenie](cleanup.html) | Zadania przerwane przez restart i jak długo przechowywane są zakończone zadania |
| [Procesy systemowe](system-tasks.html) | Procesy konserwacji, które AnsibleForms uruchamia sam, i kiedy działają |
