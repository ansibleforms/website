---
layout: default
title: "Dziennik audytu"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Dziennik audytu
{: .no_toc }

Kto co zmienił i czy było to dozwolone
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ślad audytu

Strona **Dziennik audytu** (w **Obserwowalność > Dzienniki**) zapisuje, kto co zmienił, na co pliki dziennika słabo odpowiadają. Zapisuje:

* każdą zmianę wykonaną przez API (`POST`, `PUT`, `PATCH`, `DELETE`), łącznie z próbami odrzuconymi kodem 401 lub 403
* logowania, z nazwą użytkownika, której próbowano
* zdarzenia samej aplikacji, takie jak nocne kopie zapasowe, usunięte kopie zapasowe, wyczyszczone zadania i zastosowania config seed

Każdy wpis ma czas, wykonawcę (użytkownika lub samą aplikację dla jej własnych zadań), adres IP klienta, akcję, jej cel i wynik: `success`, `failure` lub `denied`. Strzałka wiersza pokazuje jego cel i szczegóły w zapisanej postaci. Wpisów nie można zmieniać ani usuwać na tej stronie. Otworzyć ją mogą użytkownicy z opcją roli `showSettings` lub `showAuditLog`.

Adres IP to ten, który widzi AnsibleForms, czyli adres proxy, gdy aplikacja działa za proxy. Ustaw [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) na liczbę lub adresy swoich proxy, a AnsibleForms zapisze zamiast tego adres klienta, który proxy podaje w `X-Forwarded-For`; zobacz [Reverse proxy](../production/reverse-proxy.html).

---

## Czytanie dziennika

Od wersji 7.14.0 strona pokazuje wpisy z [okresu](./#the-period) wybranego obok tytułu, przy otwarciu z dzisiaj. Jej karty porównują ten okres z poprzednim:

| Karta | Co pokazuje |
|---|---|
| **Wpisy** | Wpisy z okresu |
| **Użytkownicy** | Od ilu różnych użytkowników pochodzą |
| **Niepowodzenie** | Akcje, które się nie powiodły |
| **Odmowa** | Akcje, których odmówiono |

Wykres pokazuje wpisy według wyniku, a kliknięcie dnia pokazuje tylko ten dzień. Dni i godziny są w strefie czasowej z twoich [preferencji](../profile/preferences.html).

Wyszukiwanie znajduje wpisy, które mają każde z jego słów w jednej z kolumn. Kliknięcie nagłówka kolumny sortuje według niej lub filtruje: **Czas** po pierwszym i ostatnim dniu, które zastępują wtedy okres, a **Użytkownik**, **Akcja** i **Wynik** po wartości.

**Kolumny** ukrywa kolumny, a **Eksportuj CSV** zapisuje każdy wpis, który zostawiają wyszukiwanie i filtry, a nie tylko pokazaną stronę. Do wersji 7.13 filtry były nad tabelą, z rokiem, miesiącem i dniem zamiast okresu, a przycisk nazywał się **Pobierz**.

Skrypt pobiera ten sam plik z `/api/v2/audit/download`, a liczby z kart i wykresu, od wersji 7.14.0, z `/api/v2/audit/summary`.

---

## Przechowywanie poza instancją

Aby przechowywać ślad audytu poza instancją, dla SIEM, dodaj serwer syslog, który otrzymuje wpisy audytu (zobacz [Syslog](../production/logs.html#syslog)). Każdy wpis jest wysyłany na bieżąco, jako jeden wiersz `audit {...}` z wpisem w JSON, niezależnie od poziomu serwera. Kopii w syslogu nie usuwa [retencja](../production/logs.html#retention) ani nie zastępuje jej przywrócenie bazy danych.
