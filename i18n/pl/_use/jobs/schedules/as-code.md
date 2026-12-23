---
layout: default
title: "W git i API"
parent: "Harmonogramy"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# W git i API
{: .no_toc }

Harmonogramy przechowywane w repozytorium git i ich pola w API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów i skryptów: harmonogramy spoza aplikacji.

---

## Harmonogramy w repozytorium git

Od wersji 7.8.0 harmonogramy można też przechowywać w repozytorium git, jako wpisy listy `controller_schedules:` w jego plikach YAML. Zastosowanie **Harmonogramy** może mieć najwyżej jedno repozytorium: jego wpisy są wczytywane do **Zadania > Zaplanowane** przy każdym pull, z terminem według `cron`, `rrule` lub `one_time_run`, a harmonogram utworzony lub zmieniony w aplikacji jest zapisywany z powrotem w swoim pliku i czeka na push repozytorium. Zakończenie zawsze tylko wyłącza taki harmonogram, a usunięcie go w aplikacji usuwa też jego wpis z pliku. Zobacz [Repozytoria git](../../repositories/).

---

## W API

Od wersji 7.8.0 harmonogram w API ma trzy pola planu, z których dokładnie jedno jest ustawione: `cron`, `rrule` lub `one_time_run`.

| Pole | Zawiera |
|---|---|
| `cron` | Wyrażenie cron |
| `rrule` | Regułę powtarzania, w jednym wierszu |
| `one_time_run` | Chwilę jedynego uruchomienia, czas ISO 8601 z przesunięciem lub `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Jego koniec: `never`, `date` lub `count`, jego datę, liczbę uruchomień oraz `disable` lub `remove` |
| `remove_after_run` | Harmonogram jednorazowy: `false` zachowuje go, wyłączony, po uruchomieniu |

{: .warning }
> Para, którą API przyjmowało przed wersją 7.8.0, `one_time_run: true` z `run_at`, jest przestarzała od wersji 7.8.0 i zostanie usunięta w wersji 8. Nadal jest odczytywana jako `one_time_run` w tej chwili, z ostrzeżeniem w logu serwera; `one_time_run: false` z cronem jest odczytywane jako ten cron.
