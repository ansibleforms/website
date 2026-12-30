---
layout: default
title: "Dziennik serwera"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# Dziennik serwera
{: .no_toc }

Pliki dziennika, syslog oraz jak długo przechowywane są zadania i wpisy audytu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pliki dziennika

AnsibleForms zapisuje dwa dzienniki rotowane codziennie w [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), kompresuje starsze dni i przechowuje je przez [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (domyślnie 90 od wersji 7.6.0, wcześniej 30; `0` zachowuje każdy plik; zmiana na stronie ustawień działa od razu):

* `ansibleforms.<date>.log` : wszystko na poziomie [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) i wyżej
* `ansibleforms.errors.<date>.log` : tylko błędy

Konsola, czytana przez `docker logs` lub `kubectl logs`, od wersji 7.14.0 też stosuje `LOG_LEVEL`; do wersji 7.13 miała własny poziom, `LOG_CONSOLE_LEVEL`. Wartość domyślna, `notice`, jest właściwa dla produkcji; używaj `info` lub `debug` tylko podczas diagnozowania problemów i zostaw [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) wyłączone. Poziom można zmieniać na stronach ustawień bez restartu.

Od wersji 7.14.0 to, co nadal działa, ale zostanie usunięte w późniejszej wersji, np. stare ustawienie lub zmienna, jest zapisywane w dzienniku z własnym poziomem, `deprecated`, zamiast `warning`. Zachowuje go każdy `LOG_LEVEL`, który zachowuje ostrzeżenia. Zmienna, której AnsibleForms już nie odczytuje, np. `LOG_CONSOLE_LEVEL`, jest tam wymieniana przy starcie, dopóki jest ustawiona.

---

## Strona Dziennik serwera

Strona, w **Obserwowalność > Dzienniki**, pokazuje dziennik użytkownikom z opcją roli `showLogs`. Od wersji 7.14.0 jest tabelą każdego wiersza z [okresu](../observability/#the-period) wybranego obok tytułu, przy otwarciu z dzisiaj, od najnowszych. Jej karty porównują ten okres z poprzednim:

| Karta | Co liczy |
|---|---|
| **Wpisy** | Każdy wiersz okresu |
| **Błędy** | Wiersze poziomu `error` i poważniejsze |
| **Ostrzeżenia** | Wiersze poziomu `warning` |
| **Przestarzałe** | Wiersze poziomu `deprecated` |

Wykres pokazuje to samo według dni, a kliknięcie dnia pokazuje tylko ten dzień. Tabela jest odczytywana ponownie co 2 sekundy, dopóki obejmuje dzisiejszy dzień. Nowe wiersze czekają, gdy czytasz starsze, a **Nowe wiersze** przenosi cię do nich.

Wyszukiwanie znajduje tekst w czasie, poziomie lub komunikacie, bez względu na wielkość liter. Część identyfikatora żądania daje wszystkie wiersze tego żądania. Kliknięcie nagłówka **Czas** filtruje po pierwszym i ostatnim dniu, które zastępują wtedy okres, a nagłówka **Poziom** po poziomach.

**Kolumny** ukrywa kolumny, a **Eksportuj CSV** zapisuje każdy wiersz, który zostawiają wyszukiwanie i filtry, a nie tylko pokazaną stronę. Godziny są w strefie czasowej z twoich [preferencji](../profile/preferences.html), ale dni i godziny okresu i wykresu są w strefie dziennika, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Do wersji 7.13 strona pokazywała jeden dzień naraz jako tekst, jego ostatnie wiersze w liczbie `LOG_VIEW_LINES`, z wyszukiwaniem wyrażeniem regularnym i przyciskiem **Pobierz** dla całego dnia. Skrypt nadal pobiera plik dnia z `/api/v2/log/download?date=2026-12-24`, a bez daty dzisiejszy.

---

## Wiersze JSON

Dla kolektora logów takiego jak Loki, ELK czy Splunk ustaw [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) na `json`. Każdy wiersz, na konsoli i w plikach, jest wtedy jednym obiektem JSON zamiast `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Pole | Zawartość |
|-------|---------|
| `time` | Czas, w ISO 8601 UTC |
| `level` | Poziom logowania, łącznie z `deprecated` (od 7.14.0) |
| `message` | Komunikat |
| `requestId` | Żądanie, do którego należy wiersz, gdy został zapisany podczas jego obsługi |
| `traceId` | [Ślad](tracing.html) zadania, do którego należy wiersz, w wierszach uruchomienia śledzonego zadania (od 7.13.0) |
| `role` | Rola procesu, [`AF_ROLE`](scaling.html), lub `all`, gdy nie jest ustawiona |
| `host` | Nazwa hosta maszyny lub kontenera, w którym działa proces |

Każde żądanie dostaje identyfikator: nagłówek `X-Request-Id` wysłany przez reverse proxy albo nowy. Jest zwracany w nagłówku `X-Request-Id` odpowiedzi i niesiony przez każdy wiersz zapisany podczas obsługi żądania (jako `[req <id>]` w wierszach tekstowych), więc żądanie można prześledzić w dzienniku i dopasować do dziennika proxy. Zmiana na stronie ustawień działa od razu.

---

## Syslog

Serwerami syslog zarządza się w **Ustawienia > Połączenia > Syslog**, dzięki czemu serwer syslog lub SIEM dostaje dziennik na bieżąco. Możesz dodać kilka serwerów, a każdy ma własne ustawienia:

| Ustawienie | Co robi |
|---------|--------------|
| Włączony | Cokolwiek dostają tylko włączone serwery, więc serwer można wstrzymać bez usuwania; przełączają go też **Włącz** i **Wyłącz** w menu wiersza |
| Protokół | `udp4` (domyślnie), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` lub `unix-connect` |
| Host i port | Serwer docelowy, domyślnie port `514`; protokół `unix` przyjmuje zamiast tego ścieżkę gniazda |
| Otrzymuje | Dziennik serwera, wpisy audytu lub oba (domyślnie dla nowego serwera) |
| Poziom | Najniższy poziom dziennika serwera, który otrzymuje, domyślnie `info`; wpisy audytu są wysyłane zawsze. Wiersz `deprecated` jest wysyłany jako ostrzeżenie |
| Format | `BSD` (RFC 3164, domyślnie) lub `RFC 5424` |
| Nazwa aplikacji | Nazwa, którą noszą wiersze, domyślnie `AnsibleForms` |
| Host źródłowy | Nazwa hosta, którą noszą wiersze, domyślnie `localhost` |

Zmiana działa na każdym węźle bez restartu, a strona serwera ma przycisk **Wyślij komunikat testowy**, który wysyła do niego taki komunikat. Nieosiągalny serwer nigdy nie zatrzymuje aplikacji: błąd jest zapisywany na konsoli.

Od wersji 7.3.0 serwery syslog wymagają pełnych uprawnień do ustawień, czyli opcji roli [`showSettings`](../repositories/role-options.html): sam dostęp do ustawień połączeń nie wystarcza, bo serwer syslog otrzymuje dziennik serwera i wpisy audytu.

Zmienne `LOG_SYSLOG_*` z wcześniejszych wersji są przestarzałe od wersji 7. Pierwsze uruchomienie, które znajdzie ustawioną [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST), importuje je jednorazowo jako serwer `syslog`, który otrzymuje dziennik serwera jak wcześniej, i od tej pory je ignoruje. Po tym pierwszym uruchomieniu usuń je ze środowiska i zarządzaj serwerem na stronie ustawień.

---

## Retencja

Dwa codzienne zadania z ustawieniem chronią bazę danych przed nieograniczonym rozrostem:

| Zmienna | Domyślnie | Uruchamia się o | Usuwa |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Wpisy audytu starsze niż ta wartość |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Zakończone zadania starsze niż ta wartość, z ich wynikiem |

`0` zachowuje wszystko w obu przypadkach. Porządkują jeszcze dwa codzienne zadania: o 3:00 usuwane są zapisane tokeny odświeżania starsze niż 30 dni, wygasłe unieważnienia tokenów i wygasłe tokeny API, a o 4:00 [zapisane zadania](../jobs/stored-jobs.html), których termin ważności minął lub których nikt nie używał przez [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (od wersji 7.7.0, domyślnie `0`: nigdy). Godziny są w strefie czasowej [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), a uruchamia je worker.

To są godziny domyślne. Od wersji 7.8.0 każde z tych zadań jest [procesem systemowym](../jobs/system-tasks.html) w **Zadania > System**, gdzie administrator zmienia, kiedy działa, wyłącza je (od wersji 7.9.0) i widzi każde uruchomienie z jego wynikiem.

Wynik zadań to zwykle najszybciej rosnąca tabela: strona **Stan** raportuje jej rozmiar i ostrzega, gdy przekroczy 1 GB bez ustawionej retencji. Działające zadania i zadania czekające na zatwierdzenie nigdy nie są usuwane. Wybierz retencję zadań zgodną z wymaganiami audytu, a ślad audytu przechowuj co najmniej tak samo długo.
