---
layout: default
title: "Podsumowanie"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Podsumowanie
{: .no_toc }

Co wymaga uwagi, zadania z danego okresu i ogólny stan systemu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co wymaga uwagi

Te wiersze pojawiają się u góry strony tylko wtedy, gdy jest na co spojrzeć. Kliknięcie wiersza otwiera jego stronę, a × zamyka je, dopóki nie otworzysz strony ponownie:

| Wiersz | Pojawia się, gdy |
|---|---|
| **Zadania zakończone dziś, które wymagają uwagi** | Zadanie z okresu zakończyło się ostrzeżeniem |
| **Runnery oczekujące na zatwierdzenie** | Runner lub builder poprosił o dołączenie |
| **Niepołączone** | Włączony runner lub builder nie jest połączony |
| **Repozytorium z nieudanym pull** | Ostatni pull repozytorium się nie powiódł |
| **Repozytorium z nieudanym push** | Ostatni push repozytorium się nie powiódł |
| **Dysk prawie pełny** | Dysk folderu danych jest zapełniony w 85% lub więcej |
| **Kontrole z ostrzeżeniem** | Test na stronie [Stan](status.html) jest żółty; czerwony ma własny wiersz |

---

## Zadania

Od wersji 7.14.0 strona pokazuje [okres](./#the-period) wybrany obok tytułu, przy otwarciu dzisiaj. Jej karty liczą zadania zaplanowane, działające, wstrzymane i czekające na zatwierdzenie teraz oraz te, które w tym okresie się udały i nie powiodły. Kliknięcie karty otwiera jej tabelę na stronie [Zadania](jobs.html). W wersji 7.13 strona sama wyświetlała dzisiejsze zadania.

Pod kartami są uruchomienia z okresu, jako wykres według sposobu zakończenia, z ich liczbą, wskaźnikiem sukcesu i nieudanymi. Kliknięcie dnia na wykresie pokazuje tylko ten dzień, także na kartach i w ostatnich błędach. Tytuł prowadzi do [Uruchomienia formularzy](insights.html#form-runs), dla tego samego okresu.

---

## System

Cztery karty pokazują, jak instancja działa teraz, bez względu na okres. Każda otwiera swoją stronę:

| Karta | Co pokazuje |
|---|---|
| **Runnery** | Ile jest połączonych spośród włączonych, z zadaniami, które wykonują, i tymi, które na runner czekają |
| **Moc obliczeniowa** | Używany procesor |
| **Pamięć** | Używana pamięć |
| **Pamięć masowa** | Jak zapełniony jest dysk folderu danych |

---

## Ostatnie błędy

Ostatnie pięć zadań, które nie powiodły się w okresie, każde z hostem, na którym zawiodło, i przyczyną. Kliknięcie jednego z nich otwiera zadanie, a tytuł prowadzi do [Błędy na hostach](insights.html#host-failures).

---

## Jak aktualne są dane

Strona odczytuje zadania co 30 sekund oraz od razu, gdy zmieni się zadanie, runner lub repozytorium. Wykres odświeża się najwyżej co minutę. Sprawdzenia strony **Stan** odpytują inne systemy, więc działają rzadziej: przy otwarciu strony, potem co 5 minut oraz po kliknięciu **Odśwież**.
