---
layout: default
title: "W aplikacji"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# W aplikacji
{: .no_toc }

Dzwonek w nagłówku i powiadomienia na twoim pulpicie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Dzwonek

Dzwonek w nagłówku zbiera to, co na ciebie czeka, więc jednym spojrzeniem widzisz, czy coś cię potrzebuje. Od 7.11.0 pokazuje czerwony licznik wszystkiego, co czeka, a kliknięcie otwiera menu z listą tylko tych rodzajów rzeczy, które czekają, każdy z własnym pomarańczowym licznikiem. Kliknięcie wiersza otwiera stronę, na której się tym zajmujesz.

Wiersze, w kolejności, w jakiej pokazuje je menu:

- **Wstrzymane zadania**: zadania wstrzymane i czekające na wznowienie. Otwiera **Zadania > Wstrzymane**.
- **Zadania czekające na zatwierdzenie**: zadania czekające na zatwierdzenie, którego możesz udzielić. Otwiera **Zadania > Oczekuje na zatwierdzenie**.
- **Runnery czekające na zatwierdzenie**: [runnery](../runners/list.html#approving-a-runner), które poprosiły o dołączenie. Otwiera **Połączenia > Runnery**.
- **Buildery czekające na zatwierdzenie**: [buildery](../rte/builder/installing.html#joining-the-controller), które poprosiły o dołączenie. Otwiera **Połączenia > Buildery**.
- **Repozytoria z nieudanym pull**: [repozytoria](../repositories/adding.html#the-repositories-page), których ostatni pull się nie powiódł. Otwiera **Połączenia > Repozytoria**.
- **Repozytoria z nieudanym push**: repozytoria, których ostatni push się nie powiódł. Otwiera **Połączenia > Repozytoria**.

Przy wstrzymanych zadaniach administrator liczy zadania wszystkich użytkowników, podobnie rola z `showAllJobLogs` lub `manageAllJobs`; pozostali liczą własne. Przy zatwierdzeniach administrator liczy każde czekające zadanie, pozostali te, które mogą zatwierdzić, także za użytkownika, którego zastępują; zadanie, w którym już oddano swój głos, przestaje się liczyć. Zadanie wieloetapowe liczy się raz, a nie każdy jego krok. Wiersze zadań widzą użytkownicy, którzy widzą stronę Zadania; wiersze runnerów, builderów i repozytoriów role z `showSettings` lub `showConnectionsSettings`. Etykieta zależy od licznika: **Wstrzymane zadanie** dla jednego, **Wstrzymane zadania** dla kilku.

Wiersz sam znika z menu, gdy jego przyczyna zostanie załatwiona: zadanie wznowione lub przerwane, runner zatwierdzony, kolejny pull udany. Liczniki aktualizują się na żywo, bez przeładowania. Gdy nic nie czeka, dzwonek nie pokazuje licznika, a jego menu mówi **Nic oczekującego**.

Do wersji 7.10 dzwonek liczył tylko zadania i runnery czekające na zatwierdzenie.

---

## Powiadomienia na pulpicie

Powiadomienia na pulpicie pojawiają się na twoim komputerze, poza przeglądarką, więc dowiadujesz się o swoich zadaniach, gdy pracujesz gdzie indziej: gdy zadanie się kończy lub nie powiedzie, gdy uruchamia je harmonogram albo gdy czeka na twoje zatwierdzenie.

Każdy użytkownik włącza je dla własnej przeglądarki w **Profil > Powiadomienia**: zobacz [Powiadomienia](../profile/notifications.html) w sekcji twój profil.
