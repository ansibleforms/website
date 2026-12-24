---
layout: default
title: "Podsumowanie"
nav_order: 2
translated_from: cf57ed44d8b43264c2ae84fe82597df53a21ef73
---

# Podsumowanie
{: .no_toc }

Co teraz działa, jak minął dzień i co wymaga uwagi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co wymaga uwagi

Te wiersze pojawiają się u góry strony tylko wtedy, gdy jest na co spojrzeć. Kliknięcie wiersza otwiera jego stronę:

| Wiersz | Pojawia się, gdy |
|---|---|
| **Zadania zakończone dziś, które wymagają uwagi** | Dzisiejsze zadanie zakończyło się ostrzeżeniem |
| **Runnery oczekujące na zatwierdzenie** | Runner lub builder poprosił o dołączenie |
| **Niepołączone** | Włączony runner lub builder nie jest połączony |
| **Repozytorium z nieudanym pull** | Ostatni pull repozytorium się nie powiódł |
| **Repozytorium z nieudanym push** | Ostatni push repozytorium się nie powiódł |
| **Dysk prawie pełny** | Dysk folderu danych jest zapełniony w 85% lub więcej |
| **Kontrole z ostrzeżeniem** | Test na stronie [Stan](status.html) jest żółty; czerwony ma własny wiersz |

---

## Dzisiejsze zadania

Każda z poniższych grup ma kartę z liczbą, a kliknięcie karty otwiera jej tabelę:

* **Zadania na dziś**
* **Uruchomione zadania**
* **Wstrzymane zadania**
* **Zadania do akceptacji**
* **Udane zadania dziś**
* **Nieudane zadania dziś**

Dzień zaczyna się o północy w strefie czasowej przeglądarki. Strona pokazuje zadania, które możesz zobaczyć w **Zadania**, a zaplanowane tylko wtedy, gdy możesz zobaczyć harmonogramy. Odświeża się co 30 sekund oraz od razu, gdy zmieni się zadanie, runner lub repozytorium. Sprawdzenia strony **Stan** odpytują inne systemy, więc działają rzadziej: przy otwarciu strony, potem co 5 minut oraz po kliknięciu **Odśwież**.
