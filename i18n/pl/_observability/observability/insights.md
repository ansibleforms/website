---
layout: default
title: "Analizy"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Analizy
{: .no_toc }

Co przyniosły ostatnie dni: uruchomienia, zmiany, błędy i zatwierdzenia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Od wersji 7.14.0 strony Analizy podsumowują zadania z danego okresu. [Okres, wykres i tabela](./#the-period) działają na wszystkich tak samo.

---

## Uruchomienia formularzy

Jak często działa każdy formularz, ile uruchomień się udaje i ile trwają. Uruchomienie to zadanie, które się zakończyło; kroki formularza wieloetapowego lub workflow nie liczą się osobno:

| Karta | Co pokazuje |
|---|---|
| **Uruchomienia** | Zadania, które się zakończyły, niezależnie od wyniku |
| **Wskaźnik sukcesu** | Część udanych spośród udanych i nieudanych. Zadanie zakończone ostrzeżeniem liczy się jako udane |
| **Nieudane uruchomienia** | Zadania, które się nie powiodły |
| **Średni czas trwania** | Jak długo trwały udane uruchomienia, bez czasu wstrzymania |
| **Średnie oczekiwanie** | Jak długo zadania czekały na runner |

Wykres pokazuje uruchomienia według sposobu zakończenia: udane, nieudane, przerwane, odrzucone lub porzucone. Tabela ma wiersz dla każdego formularza, z tymi samymi liczbami, najdłuższym uruchomieniem, liczbą użytkowników, którzy go uruchomili, tym, kto uruchamiał go najczęściej, i ostatnim uruchomieniem.

Strona obejmuje każde nadal przechowywane zadanie, także sprzed wersji 7.14.0. Tylko oczekiwanie jest zapisywane dopiero od wersji 7.14.0.

---

## Zmiany na hostach

Co zadania zmieniły na każdym hoście. Karty liczą zmiany oraz hosty, zadania i formularze, z których pochodzą. Zmiana to zadanie Ansible, które Ansible zgłasza jako zmienione, a zadanie w [trybie check](../jobs/actions.html#check-mode) nie ma żadnej.

Tabela ma wiersz dla każdego zadania i hosta: zadania Ansible, które coś zmieniły, formularz, kto uruchomił zadanie i kto je zatwierdził. Strzałka wiersza wyświetla jego zadania Ansible po kolei, a numer zadania otwiera zadanie. Strona obejmuje każde nadal przechowywane zadanie.

---

## Błędy na hostach

Co się nie powiodło na każdym hoście i dlaczego. Karty liczą błędy oraz hosty, zadania i formularze, z których pochodzą. Wykres odróżnia nieudane zadania Ansible od hostów, które były **Nieosiągalny**.

Tabela jest taka jak na stronie **Zmiany na hostach**, z błędem każdego zadania Ansible zamiast zatwierdzających. To, co playbook ignoruje lub obsługuje w rescue, nie jest błędem, a zadania, które nie powiodło się przed dotarciem do hosta, tu nie ma: znajdziesz je na stronie [Zadania](jobs.html). Strona obejmuje każde nadal przechowywane zadanie.

---

## Zatwierdzenia

Jak zakończyło się każde [zatwierdzenie](../forms/approval.html). Zatwierdzenie z kilkoma etapami liczy się raz dla każdego etapu:

| Karta | Co pokazuje |
|---|---|
| **Zatwierdzone** | Zatwierdzenia, które ktoś zatwierdził |
| **Odrzucone** | Te, które ktoś odrzucił |
| **Wygasłe** | Te, o których nikt nie zdecydował na czas, niezależnie od tego, czy zadanie działało potem dalej, czy zostało odrzucone |
| **Średnie oczekiwanie** | Jak długo zadania czekały na decyzję |

Tabela ma wiersz dla każdego z nich: formularz, zatwierdzenie, kto o nim zdecydował i w czyim imieniu, jak długo czekało zadanie, wynik i komentarz. Numer zadania otwiera zadanie.

Historia zaczyna się od wersji 7.14.0 i jest przechowywana przez 90 dni. Aktualizacja wypełnia ją głosami z 90 poprzednich dni, bez czasu oczekiwania zadań i bez zatwierdzeń, które wygasły.
