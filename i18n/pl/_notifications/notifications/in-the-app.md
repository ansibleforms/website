---
layout: default
title: W aplikacji
nav_order: 5
translated_from: e50642331c035c5c0fdeccbd61a1e728ad0c54d9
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
- **Buildery czekające na zatwierdzenie**: [buildery](../rte/builder.html#joining-the-controller), które poprosiły o dołączenie. Otwiera **Połączenia > Buildery**.
- **Repozytoria z nieudanym pull**: [repozytoria](../repositories/adding.html#the-repositories-page), których ostatni pull się nie powiódł. Otwiera **Połączenia > Repozytoria**.
- **Repozytoria z nieudanym push**: repozytoria, których ostatni push się nie powiódł. Otwiera **Połączenia > Repozytoria**.

Administrator liczy zadania wszystkich użytkowników, podobnie rola z `showAllJobLogs` lub `manageAllJobs`; pozostali liczą własne. Zadanie wieloetapowe liczy się raz, a nie każdy jego krok. Wiersze zadań widzą użytkownicy, którzy widzą stronę Zadania; wiersze runnerów, builderów i repozytoriów role z `showSettings` lub `showConnectionsSettings`. Etykieta zależy od licznika: **Wstrzymane zadanie** dla jednego, **Wstrzymane zadania** lub **Wstrzymanych zadań** dla więcej.

Wiersz sam znika z menu, gdy jego przyczyna zostanie załatwiona: zadanie wznowione lub przerwane, runner zatwierdzony, kolejny pull udany. Liczniki aktualizują się na żywo, bez przeładowania. Gdy nic nie czeka, dzwonek nie pokazuje licznika, a jego menu mówi **Nic oczekującego**.

Do wersji 7.10 dzwonek liczył tylko zadania i runnery czekające na zatwierdzenie.

---

## Powiadomienia na pulpicie

Powiadomienia na pulpicie pojawiają się na twoim komputerze, poza przeglądarką, więc dowiadujesz się o swoich zadaniach, gdy pracujesz gdzie indziej. Włączasz je dla tej przeglądarki w **Profil > Preferencje**, na karcie **Powiadomienia** (od 7.3.0).

### Co je wywołuje

- **Kończy się zadanie, które uruchomiłeś**: formularz, jak poszło i jak długo trwało.
- **Zadanie czeka na twoje zatwierdzenie**: formularz, numer zadania i kto je uruchomił.

Kliknięcie pierwszego otwiera to zadanie; kliknięcie drugiego otwiera zadania czekające na zatwierdzenie.

### Zanim zaczniesz

- Twoja rola musi pozwalać ci widzieć zadania (`showJobs`).
- Za pierwszym razem przeglądarka prosi o zgodę; udziel jej.
- Jeśli przeglądarka blokuje witrynę, przełącznik pozostaje wyłączony i podpowiada, jak ją dopuścić.
- Witryna musi działać na `https`: zwykłe `http` nie może wyświetlać powiadomień.

### Zatwierdź i Odrzuć w powiadomieniu

- Chrome i Edge pokazują w powiadomieniu o zatwierdzeniu przyciski **Zatwierdź** i **Odrzuć**.
- Firefox i Safari pokazują powiadomienie bez nich.
- Witryna z certyfikatem samopodpisanym również nie pokazuje przycisków.

### Kiedy przychodzą

- Tylko gdy otwarta jest karta AnsibleForms, nawet w tle.
- Raz, niezależnie od liczby otwartych kart.
- Nie dla kroków zadania wieloetapowego, tylko dla samego zadania.
- Nie dla zadania, które właśnie oglądasz.
