---
layout: default
title: "Dziennik audytu"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Każdy wpis ma czas, wykonawcę (użytkownika lub samą aplikację dla jej własnych zadań), adres IP klienta, akcję, jej cel i wynik: `success`, `failure` lub `denied`. Strona filtruje po wykonawcy, akcji, wyniku oraz, od wersji 7.7.0, po roku, miesiącu lub dniu, a **Pobierz** zapisuje wpisy jako plik CSV. Otworzyć ją mogą użytkownicy z opcją roli `showSettings` lub `showAuditLog`.

Adres IP to ten, który widzi AnsibleForms, czyli adres proxy, gdy aplikacja działa za proxy. Ustaw [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) na liczbę lub adresy swoich proxy, a AnsibleForms zapisze zamiast tego adres klienta, który proxy podaje w `X-Forwarded-For`; zobacz [Reverse proxy](../production/reverse-proxy.html).

---

## Przechowywanie poza instancją

Aby przechowywać ślad audytu poza instancją, dla SIEM, dodaj serwer syslog, który otrzymuje wpisy audytu (zobacz [Syslog](../production/logs.html#syslog)). Każdy wpis jest wysyłany na bieżąco, jako jeden wiersz `audit {...}` z wpisem w JSON, niezależnie od poziomu serwera. Kopii w syslogu nie usuwa [retencja](../production/logs.html#retention) ani nie zastępuje jej przywrócenie bazy danych.
