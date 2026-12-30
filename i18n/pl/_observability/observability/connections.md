---
layout: default
title: "Połączenia"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Połączenia
{: .no_toc }

Czy repozytoria, runnery, buildery i powiadomienia działają
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Od wersji 7.14.0 strony Połączenia pokazują, co działo się z systemami skonfigurowanymi w **Ustawienia > Połączenia**. [Okres, wykres i tabela](./#the-period) działają na wszystkich tak samo.

---

## Repozytoria

Każdy pull i push [repozytoriów](../repositories/). Klonowanie i reset liczą się jako pull:

| Karta | Co pokazuje |
|---|---|
| **Pull** | Operacje pull, także nieudane |
| **Push** | Operacje push, także nieudane |
| **Nieudane** | Operacje pull i push, które się nie powiodły |
| **Średni czas** | Jak długo trwały udane |

Tabela ma wiersz dla każdej operacji: repozytorium, kto lub co ją rozpoczęło, ile trwała, czy się udała, a gdy się nie powiodła, błąd git. Rozpoczyna ją użytkownik, harmonogram, workflow, start serwera lub zmiana ustawień. Operacja, której węzeł zatrzymał się w połowie, jest pokazana jako **Przerwane**.

Karty i wykres liczą każdy pull i push, a tabela wyświetla ostatnie 1000. Historia zaczyna się od wersji 7.14.0 i jest przechowywana przez 90 dni.

---

## Runnery

Czy runnery nadążają, czy potrzebują więcej miejsc:

| Karta | Co pokazuje |
|---|---|
| **Uruchomione teraz** | Zadania działające z liczby miejsc wszystkich runnerów, te, które czekają na miejsce, i ile runnerów jest połączonych. Ma oznaczenie **Rozłączony**, gdy któryś nie jest połączony, i **Pełny**, gdy nie ma wolnego miejsca |
| **Najwięcej naraz** | Najwięcej zadań, które działały jednocześnie w okresie, i średnia |
| **Zakończone zadania** | Zadania, które się zakończyły, i ile z nich się nie powiodło |
| **Czas z oczekującymi** | Jak długo co najmniej jedno zadanie czekało na miejsce |

Wykres pokazuje zakończone zadania według sposobu zakończenia. Tabela ma wiersz dla każdej godziny i runnera, z tymi samymi liczbami i czasem, przez który runner był rozłączony.

Gdy zadania często czekają, daj runnerom więcej miejsc lub dodaj runner. AWX, Jenkins i inne produkty zewnętrzne mają własną kolejkę, której AnsibleForms nie widzi: wszystkie ich zadania liczą się jako działające.

Historia zaczyna się od wersji 7.14.0 i jest przechowywana przez 90 dni. Zakończone zadania są odczytywane z zadań, więc wcześniejsze dni też je pokazują.

---

## Buildery

Ta sama strona dla [builderów](../rte/builder.html), o obrazach, które budują: karty, wykres, tabela i historia są takie jak na stronie **Runnery**.

---

## Powiadomienia

Powiadomienia, które AnsibleForms wysłał przez [kanały](../notification-channels.html), i te, których nie wysłał:

| Karta | Co pokazuje |
|---|---|
| **Powiadomienia** | Wszystkie, po jednym dla każdego kanału |
| **Wskaźnik sukcesu** | Część wysłanych spośród wysłanych i nieudanych |
| **Nieudane** | Te, których nie udało się wysłać |
| **Pominięte** | Te, których nie próbowano wysłać, np. gdy kanał jest wyłączony lub nie ma serwera poczty |

Tabela ma wiersz dla każdego z nich: kanał i jego typ, czego dotyczyło, formularz, odbiorcy e-maila, wynik i przyczyna. Numer zadania otwiera zadanie. Sama wiadomość nie jest przechowywana.

Historia zaczyna się od wersji 7.14.0 i jest przechowywana przez 90 dni.
