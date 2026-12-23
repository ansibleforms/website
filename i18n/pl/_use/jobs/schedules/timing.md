---
layout: default
title: "Terminy i zakończenie"
parent: "Harmonogramy"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Terminy i zakończenie
{: .no_toc }

Według cron, według reguły powtarzania lub raz, i kiedy się kończy
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla użytkowników z `allowScheduledJobs`: kiedy harmonogram działa i kiedy się kończy.

---

## Planowanie harmonogramu

Harmonogram jest planowany na jeden z trzech sposobów, wybierany w polu **Rodzaj harmonogramu** na jego karcie **Harmonogram**; rrule jest nowością w 7.8.0.

| Plan | Uruchamia się | Zobacz |
|---|---|---|
| **Cron** | Cyklicznie, według wyrażenia cron w strefie czasowej serwera | [Wyrażenia cron i strefa czasowa](#cron-expressions-and-time-zone) |
| **Reguła powtarzania (rrule)** | Cyklicznie, według reguły iCal we własnej strefie czasowej | [Reguły powtarzania](#recurrence-rules) |
| **Jednorazowe uruchomienie** | Raz, w danym dniu i o danej godzinie | [Jak działa harmonogram](running.html#how-a-schedule-runs) |

Przy cronie lub regule rrule edytor pokazuje trzy następne uruchomienia i zatrzymuje je na końcu harmonogramu. Zmiana planu zachowuje tylko wybrany: harmonogram przełączony z crona na regułę rrule traci swój cron.

---

## Wyrażenia cron i strefa czasowa

Harmonogram cykliczny może przyjąć standardowe 5-polowe wyrażenie cron: minuta, godzina, dzień miesiąca, miesiąc i dzień tygodnia.

| Wyrażenie | Uruchamia się |
|---|---|
| `*/15 * * * *` | Co 15 minut |
| `0 2 * * *` | Codziennie o 02:00 |
| `30 7 * * 1-5` | Od poniedziałku do piątku o 07:30 |
| `0 0 1 * *` | O północy pierwszego dnia każdego miesiąca |

Edytor cron opisuje wyrażenie słowami, oferuje gotowe ustawienia i pokazuje podgląd następnych uruchomień. Serwer odrzuca wyrażenie, którego nie potrafi wykonać, lub takie, które nigdy nie może wystąpić. Więcej przykładów i funkcje cron, których edytor nie akceptuje, znajdziesz w FAQ w [Jakich wyrażeń cron mogę używać?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Harmonogramy cron działają w strefie czasowej serwera, ustawianej przez [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (domyślnie `UTC`), a nie w strefie czasowej twojego profilu czy przeglądarki. Edytor cron pokazuje podgląd następnych uruchomień w tej samej strefie.

---

## Reguły powtarzania

Od wersji 7.8.0 harmonogram cykliczny może zamiast tego przyjąć regułę powtarzania iCal (rrule), która działa we własnej strefie czasowej.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

Pierwsza uruchamia się codziennie o 02:00 w Brukseli, druga w każdy poniedziałek o 06:00 UTC, trzecia w ostatni dzień roboczy każdego miesiąca o 07:30 w Nowym Jorku. Reguła to jeden wiersz, a jej części są oddzielone spacjami:

| Część | Co określa |
|---|---|
| `DTSTART` | Pierwsze uruchomienie, z `TZID` (strefa IANA, np. `Europe/Brussels`, lub przesunięcie, np. `UTC+5` czy `GMT-3`) albo w UTC z końcówką `Z` |
| `RRULE` | Kiedy się powtarza: `FREQ` z `INTERVAL` równym co najmniej 1 oraz `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … w razie potrzeby; jedna lub więcej |
| `EXRULE` | Opcjonalnie: reguła uruchomień do pominięcia |

Serwer odrzuca regułę, której nie potrafi wykonać, i podaje przyczynę:

- brak `DTSTART`, więcej niż jeden albo jeden bez strefy czasowej, a także `EXDATE` lub `RDATE`;
- reguła bez `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` z liczbą (`5MO`) albo `COUNT` razem z `UNTIL`;
- `COUNT` powyżej 999, liczba `BYxxx` spoza zakresu (`BYHOUR` od 0 do 23, `BYSETPOS` od 1 do 366 lub od -366 do -1 …), `WKST`, który nie jest dniem tygodnia, `DTSTART` lub `UNTIL`, który nie jest prawdziwą datą (`20300230`), albo część podana dwukrotnie w regule;
- reguła, która nigdy się nie uruchamia: brak uruchomienia w ciągu 50 lat od jej `DTSTART`, np. `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` od północy, która trafia tylko w parzyste godziny.

Edytor to pole tekstowe: nowa reguła rrule zaczyna jako codziennie o północy w strefie czasowej twojej przeglądarki. Od razu mówi, dlaczego reguła zostałaby odrzucona, a w przeciwnym razie pokazuje jej trzy następne uruchomienia we własnej strefie czasowej reguły lub **Ta reguła rrule nie ma już żadnego uruchomienia.**, gdy jej `UNTIL` lub `COUNT` już minęło. Godzina pomijana przez zmianę czasu uruchamia się, gdy zegar do niej dojdzie (02:30 uruchamia się o 03:30 w noc, gdy zegar przeskakuje z 02:00 na 03:00), tak jak w cronie; godzina, którą zegar pokazuje dwa razy, uruchamia się raz, za pierwszym razem.

---

## Koniec harmonogramu

Od wersji 7.8.0 harmonogram planowany cronem lub regułą rrule może się kończyć; w **Koniec** na jego karcie **Harmonogram** wybierz jedną opcję.

| Koniec | Harmonogram kończy się |
|---|---|
| **Nigdy** | Nigdy: wartość domyślna i każdy harmonogram sprzed wersji 7.8.0 |
| **W dniu** | W wybranym dniu i o wybranej godzinie: po tej chwili nie ma już uruchomień |
| **Po** … **uruchomieniach** | Gdy uruchomi łącznie tyle zadań, ile wymieniono, tych z jego karty **Uruchomienia**; pole pokazuje, ile było dotąd |

**Po zakończeniu** jest wyłączany (**Wyłącz**, wartość domyślna) lub usuwany (**Usuń**). Zadanie systemowe **Zakończ wygasłe harmonogramy** stosuje końce co minutę, a harmonogram, który osiąga swoją liczbę uruchomień, kończy się zaraz po ostatnim z nich. Własne `UNTIL` lub `COUNT` reguły rrule nadal obowiązuje; koniec działa dodatkowo.

Harmonogram jednorazowy nie ma końca: kończy się wraz ze swoim uruchomieniem. Jego przełącznik **Usuń po uruchomieniu**, domyślnie włączony, usuwa go po uruchomieniu; gdy jest wyłączony, harmonogram zostaje po uruchomieniu wyłączony i zachowany wraz z wynikiem.
