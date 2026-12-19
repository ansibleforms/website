---
layout: default
title: W aplikacji
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# W aplikacji
{: .no_toc }

Dzwonek w nagłówku i powiadomienia na Twoim pulpicie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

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

## Powiadomienia na pulpicie

Powiadomienia na pulpicie włącza się w **Profil > Preferencje**.

Od wersji 7.3.0 karta **Powiadomienia** włącza powiadomienia na pulpicie w tej przeglądarce, dla użytkowników, których rola ustawia `showJobs`.

Za pierwszym razem przeglądarka prosi o zgodę. Gdy blokuje powiadomienia dla tej witryny, przełącznik pozostaje wyłączony i podpowiada, jak je dopuścić, a witryna na zwykłym `http` w ogóle nie może ich wyświetlać. Po włączeniu powiadomienie pojawia się:

| Kiedy | Treść | Kliknięcie w nie |
|---|---|---|
| Kończy się zadanie, które uruchomiłeś | Formularz i jego wynik, np. *Patch Linux servers: Zakończone powodzeniem*, z numerem zadania i czasem trwania | Przenosi kartę na wierzch, na to zadanie |
| Zadanie czeka na twoje zatwierdzenie | Formularz, numer zadania i kto je uruchomił, z przyciskami **Zatwierdź** i **Odrzuć** | Otwiera zadania czekające na zatwierdzenie |

Przyciski **Zatwierdź** i **Odrzuć** pojawiają się w Chrome i Edge; Firefox i Safari pokazują powiadomienie bez nich, podobnie jak witryna z certyfikatem samopodpisanym, ponieważ przyciski wymagają service workera. Powiadomienia przychodzą tylko wtedy, gdy otwarta jest karta AnsibleForms, nawet w tle: po zamknięciu wszystkich kart nic nie jest wysyłane. Każde pojawia się raz, niezależnie od liczby otwartych kart, a kroki zadania wieloetapowego i zadanie, które właśnie oglądasz, nie generują powiadomień.
