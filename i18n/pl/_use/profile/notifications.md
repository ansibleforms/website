---
layout: default
title: "Powiadomienia"
parent: "Twój profil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Powiadomienia
{: .no_toc }

Powiadomienia na pulpicie o twoich zadaniach i które zadania je wywołują
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego, kto śledzi zadania: dowiaduj się o nich na pulpicie, gdy pracujesz w innym oknie.

Od wersji 7.12.0 to osobny widok, **Profil > Powiadomienia**. Wcześniej była to karta w **Profil > Preferencje** (od wersji 7.3.0). Pojawia się tylko wtedy, gdy twoja rola pozwala ci widzieć zadania (`showJobs`).

---

## Włączanie

Włącz **Powiadomienia na pulpicie**, wybierz, co je wywołuje, a potem **Zapisz**. Opcje pojawiają się pod przełącznikiem, gdy jest włączony.

- Za pierwszym razem przeglądarka prosi o zgodę; udziel jej.
- Wybory są zapisywane w tej przeglądarce, więc w innej ustaw je ponownie. Wybór sprzed wersji 7.12.0 zostaje zachowany.
- Jeśli przeglądarka blokuje witrynę, przełącznik pozostaje wyłączony i mówi o tym: zezwól na powiadomienia w ustawieniach przeglądarki dla tej witryny, a potem włącz go ponownie.
- Witryna musi działać na `https`: zwykłe `http` nie może wyświetlać powiadomień.

---

## Co je wywołuje

Każde zdarzenie ma własną opcję: **Wyłączone**, dla twoich zadań albo dla zadań wszystkich:

| Zdarzenie | Kiedy | Możliwości | Na początku |
|---|---|---|---|
| **Koniec zadań** | Zadanie, którego nie uruchomił harmonogram ani **Uruchom później**, się kończy, niezależnie od wyniku | **Moje zadania**, **Zadania wszystkich** | **Moje zadania** |
| **Nieudane zadania** | Zadanie, także zaplanowane, się nie powiedzie, zostanie przerwane, odrzucone lub porzucone albo skończy się z ostrzeżeniem | **Moje zadania**, **Zadania wszystkich** | **Wyłączone** |
| **Start zaplanowanych zadań** | Harmonogram lub **Uruchom później** uruchamia zadanie | **Moje harmonogramy**, **Harmonogramy wszystkich** | **Wyłączone** |
| **Koniec zaplanowanych zadań** | Kończy się zadanie uruchomione przez harmonogram lub **Uruchom później** | **Moje harmonogramy**, **Harmonogramy wszystkich** | **Wyłączone** |
| **Zadania czekające na akceptację** | Zadanie zatrzymuje się w oczekiwaniu na zatwierdzenie | **Do mojej akceptacji**, **Wszystkich** | **Do mojej akceptacji** |

- **Moje harmonogramy** to zadania zaplanowane przez ciebie przez **Uruchom później**. Harmonogramy cykliczne do nikogo nie należą, więc obejmuje je tylko **Harmonogramy wszystkich**.
- **Do mojej akceptacji** to zadania, które możesz zatwierdzić.
- Opcje dotyczące **Wszystkich** pojawiają się tylko wtedy, gdy twoja rola widzi wszystkie zadania (`showAllJobLogs` lub `manageAllJobs`).

Zadanie pasujące do kilku opcji powiadamia tylko raz.

---

## Kiedy się pojawiają

Wywołuje je sama aplikacja, więc musi być otwarta:

- Tylko gdy otwarta jest karta AnsibleForms, nawet w tle.
- Raz, niezależnie od liczby otwartych kart.
- Nie dla kroków zadania wieloetapowego, tylko dla samego zadania.
- Nie dla zadania, na które właśnie patrzysz, ani dla zatwierdzenia zadania uruchomionego przez ciebie.

Kliknięcie powiadomienia otwiera jego zadanie; kliknięcie zatwierdzenia otwiera zadania czekające na zatwierdzenie.

---

## Zatwierdź i Odrzuć w powiadomieniu

W Chrome i Edge powiadomienie o zatwierdzeniu ma **Zatwierdź** i **Odrzuć**, które głosują od razu, bez komentarza.

- Firefox i Safari pokazują powiadomienie bez nich.
- Witryna z certyfikatem samopodpisanym również nie pokazuje przycisków.
- Od wersji 7.12.0 zamyka się samo, gdy zadanie nie czeka już na twój głos.

Inne sposoby odpowiadania opisuje strona [Odpowiadanie na prośbę o zatwierdzenie](approvals/answering.html#where-you-can-answer).
