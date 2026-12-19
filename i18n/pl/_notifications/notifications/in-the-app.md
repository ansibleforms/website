---
layout: default
title: W aplikacji
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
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

Powiadomienia na pulpicie pojawiają się na twoim komputerze, poza przeglądarką, więc dowiadujesz się o swoich zadaniach, gdy pracujesz gdzie indziej. Od 7.12.0 mają własny widok, **Profil > Powiadomienia**; wcześniej były kartą **Powiadomienia** w **Profil > Preferencje** (od 7.3.0).

Włącz **Powiadomienia na pulpicie** dla tej przeglądarki, a potem wybierz, co je wywołuje. Opcje pojawiają się pod przełącznikiem, gdy jest włączony, i czekają na **Zapisz**.

### Co je wywołuje

- **Koniec zadań**: gdy zadanie się kończy, w dowolny sposób. Zaplanowane mają własny wybór.
- **Nieudane zadania**: gdy zadanie się nie powiedzie, zostanie przerwane lub odrzucone albo skończy z ostrzeżeniem.
- **Zadania czekające na akceptację**: gdy zadanie zatrzymuje się do akceptacji.
- **Start zaplanowanych zadań**: gdy harmonogram lub Uruchom później uruchamia zadanie.
- **Koniec zaplanowanych zadań**: gdy kończy się zadanie uruchomione przez harmonogram lub Uruchom później.

Każda opcja to **Wyłączone**, twoje albo wszystkich:

- **Moje zadania**: zadania, które uruchomiłeś. To domyślna opcja dla **Koniec zadań**.
- **Do mojej akceptacji**: zadania, które możesz zatwierdzić, domyślne dla akceptacji.
- **Moje harmonogramy**: zadania zaplanowane przez ciebie przez Uruchom później.
- **Zadania wszystkich**, **Harmonogramy wszystkich** i **Wszystkich**: każdego użytkownika, z cyklicznymi harmonogramami.

Zadanie pasujące do kilku opcji powiadamia tylko raz. Kliknięcie powiadomienia otwiera to zadanie; kliknięcie akceptacji otwiera zadania czekające na zatwierdzenie.

### Zanim zaczniesz

- Twoja rola musi pozwalać ci widzieć zadania (`showJobs`).
- Opcje **Zadania wszystkich** i podobne wymagają roli, która widzi wszystkie zadania (`showAllJobLogs` lub `manageAllJobs`).
- Za pierwszym razem przeglądarka prosi o zgodę; udziel jej.
- Wybory są zapisywane w tej przeglądarce; wybór sprzed 7.12.0 zostaje zachowany.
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
- Powiadomienie o zatwierdzeniu zamyka się samo, gdy job nie czeka już na twój głos (od 7.12.0).
