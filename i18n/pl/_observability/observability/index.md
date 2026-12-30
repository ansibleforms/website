---
layout: default
title: "Strony obserwowalności"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Strony obserwowalności
{: .no_toc }

Jak instancja działa teraz i co się na niej wydarzyło
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Strony

Od wersji 7.13.0 **Obserwowalność** w nagłówku otwiera strony, które pokazują, jak działa instancja i co się na niej wydarzyło. Niczego się tam nie konfiguruje: to pozostaje w **Ustawienia**. Od wersji 7.14.0 są w pięciu grupach:

| Grupa | Strona | Co pokazuje |
|---|---|---|
| **Przegląd** | [**Podsumowanie**](summary.html) | Co wymaga uwagi, zadania z danego okresu i ogólny stan systemu |
| | [**Zadania**](jobs.html) | Zadania zaplanowane, działające i oczekujące teraz oraz te, które zakończyły się w danym okresie |
| | [**Topologia**](topology.html) | Węzły kontrolera, runnery i buildery oraz sposób połączenia każdego z nich |
| | [**Stan**](status.html) | Kondycja instancji i systemów, od których zależy |
| **Analizy** | [**Uruchomienia formularzy**](insights.html#form-runs) | Jak często działa każdy formularz, ile uruchomień się udaje i ile trwają |
| | [**Zmiany na hostach**](insights.html#host-changes) | Co zadania zmieniły na każdym hoście |
| | [**Błędy na hostach**](insights.html#host-failures) | Co się nie powiodło na każdym hoście i dlaczego |
| | [**Zatwierdzenia**](insights.html#approvals) | Jak zakończyło się każde zatwierdzenie, kto o nim zdecydował i jak długo czekało jego zadanie |
| **Zasoby** | [**Moc obliczeniowa**](resources.html#compute) | Procesor, którego używa serwer |
| | [**Pamięć**](resources.html#memory) | Pamięć, której używa serwer |
| | [**Sieć**](resources.html#network) | Żądania HTTP, które serwer odbiera i wysyła |
| | [**Pamięć masowa**](resources.html#storage) | Miejsce na dysku i rozmiar każdego trwałego folderu |
| **Połączenia** | [**Repozytoria**](connections.html#repositories) | Operacje pull i push oraz dlaczego niektóre się nie powiodły |
| | [**Runnery**](connections.html#runners) | Czy runnery nadążają z zadaniami |
| | [**Buildery**](connections.html#builders) | To samo dla builderów |
| | [**Powiadomienia**](connections.html#notifications) | Powiadomienia wysłane, niewysłane i przyczyny |
| **Dzienniki** | [**Dziennik audytu**](audit-log.html) | Kto co zmienił i czy było to dozwolone |
| | [**Dziennik serwera**](../production/logs.html#the-server-log-page) | Własny dziennik serwera, do rozwiązywania problemów |

W wersji 7.13 były **Podsumowanie**, **Topologia**, **Zasoby** (jedna strona), **Stan** i dwa dzienniki. Przed wersją 7.13.0 **Stan**, **Dziennik audytu** i **Dziennik serwera** były w **Ustawienia**.

---

## Kto je widzi

Każda strona wymaga [opcji roli](../repositories/role-options.html):

| Opcja roli | Co otwiera |
|---|---|
| `showObservability` | Każdą stronę oprócz dwóch dzienników |
| `showAuditLog` | **Dziennik audytu** |
| `showLogs` | **Dziennik serwera** |

`showSettings` otwiera wszystkie oprócz **Dziennik serwera**, który zawsze wymaga `showLogs`. Użytkownik, który nie może widzieć zadań każdego użytkownika (`showAllJobLogs`), widzi na stronach **Podsumowanie**, **Zadania**, stronach Analizy i **Powiadomienia** tylko własne zadania oraz te, które czekają na zatwierdzenie, którego może udzielić.

---

## Okres

Od wersji 7.14.0 lista rozwijana obok tytułu wybiera dni, które pokazuje strona. **Topologia** i **Stan** jej nie mają, bo pokazują, jak jest teraz:

| Wybór | Co obejmuje |
|---|---|
| **Dzisiaj** | Od północy; na tym otwiera się strona |
| **W tym tygodniu**, **W zeszłym tygodniu** | Tydzień zaczyna się w poniedziałek |
| **W tym miesiącu**, **W zeszłym miesiącu** | Miesiąc kalendarzowy |
| **Ostatnie 90 dni** | Każdy przechowywany dzień, więc liczba zależy od tego, jak długo są przechowywane dane danej strony, najwyżej 365 dni |

Dni są liczone w strefie czasowej z twoich [preferencji](../profile/preferences.html). Tylko **Dziennik serwera** liczy je w strefie czasowej dziennika, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Karty, wykres i tabela

Strony z okresem czyta się tak samo, z wyjątkiem **Podsumowanie** i **Zadania**, które mają własny układ:

* **Karty** zawierają liczby z okresu, porównane z poprzednim okresem. Okres, który jeszcze trwa, jest porównywany z tą samą częścią poprzedniego, czyli ten tydzień do teraz z zeszłym tygodniem do tej samej chwili. Kreska oznacza, że poprzedni okres nie jest w pełni przechowywany.
* **Wykres** ma słupek dla każdego dnia lub dla każdej godziny, gdy okres to jeden dzień. Kliknięcie słupka zawęża do niego karty i tabelę. Na stronach **Moc obliczeniowa**, **Pamięć**, **Sieć**, **Runnery** i **Buildery** kliknięcie dnia pokazuje też jego godziny, a **Wszystkie dni** wraca.
* **Wiersz** na stronach Analizy oraz **Repozytoria** i **Powiadomienia** też można kliknąć: karty i wykres pokazują wtedy tylko ten wiersz.
* Drugie kliknięcie tego samego słupka lub wiersza, kliknięcie obok niego lub Escape znów pokazuje cały okres.
* **Wyszukiwanie** szuka w każdej kolumnie, a kliknięcie nagłówka kolumny otwiera jej [menu](../jobs/#the-jobs-page) do sortowania i filtrowania.
* **Kolumny** ukrywa i pokazuje kolumny, a **Eksportuj CSV** zapisuje wiersze, które zostawiają wyszukiwanie i filtry.

Strony Analizy i **Powiadomienia** odczytują najwyżej ostatnie 1000 wierszy okresu i informują, gdy jest ich więcej: aby zobaczyć pozostałe, wybierz krótszy okres. **Uruchomienia formularzy** nie ma takiego limitu.

---

## Jak długo dane są przechowywane

To, co pokazują strony, pochodzi z różnych miejsc, a każde ma własny limit wieku:

| Strony | Przechowywane przez |
|---|---|
| **Podsumowanie**, **Zadania**, **Uruchomienia formularzy**, **Zmiany na hostach**, **Błędy na hostach** | Tak długo jak zadania: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), domyślnie 90 dni |
| **Zatwierdzenia**, strony Zasoby, strony Połączenia | 90 dni, zapisywane od wersji 7.14.0 |
| **Dziennik audytu** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), domyślnie 365 dni |
| **Dziennik serwera** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), domyślnie 90 dni |

---

## Wyłączanie

Od wersji 7.14.0 przełącznik **Obserwowalność** w **Ustawienia > Wygląd > Linki** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), domyślnie włączony) ukrywa strony dla wszystkich, także dla adminów. Działa bez restartu.

Dwa dzienniki zostają dla tych, którzy mogą je czytać, a link w nagłówku nazywa się wtedy **Dzienniki**. Dopóki jest wyłączony, do historii zatwierdzeń, zasobów i połączeń nic nie jest dodawane. To, co zapisano wcześniej, i tak znika po 90 dniach.

---

## Dla innych narzędzi

System monitorowania, narzędzie do śledzenia lub SIEM otrzymuje dane bez tych stron:

| Strona | Co pokazuje |
|---|---|
| [Monitorowanie](../production/monitoring.html) | Sondy stanu i metryki Prometheus |
| [Śledzenie](../production/tracing.html) | Ślad OpenTelemetry każdego zadania |
| [Syslog](../production/logs.html#syslog) | Dziennik serwera i wpisy audytu, wysyłane w chwili zapisu |
