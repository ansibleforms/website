---
layout: default
title: "Zmienne w pliku"
parent: "Sekrety ze środowiska"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Zmienne w pliku
{: .no_toc }

Zapisz zmienną zamiast sekretu, w config seedzie lub w git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: co robi `${VARIABLE}` w pliku i czym różnią się zasady seeda i repozytorium.

---

## Zapis zmiennej

Zmienną zapisuje się jako `${NAME}`, z literami, cyframi i `_` w nazwie:

| Piszesz | Co się dzieje |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | Hasłem jest wartość zmiennej |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | To nie jest zmienna: nie ma wartości domyślnych |
| `password: $LDAP_BIND_PASSWORD` | To nie jest zmienna: nawiasy klamrowe są wymagane |

Wybieraj nazwy, które mówią, do czego służy sekret, i które nie są [ustawieniem serwera](../customization/).

---

## Seed i repozytorium

[Config seed](../seed/) i pliki [repozytorium git](../repositories/config-as-code.html) odczytują zmienne według nieco innych zasad:

|  | Config seed | Repozytorium git |
|---|---|---|
| Gdzie `${VARIABLE}` jest zastępowane | W każdej wartości tekstowej | Tylko w polach sekretów, takich jak `password`, `client_key` lub `api_key`; gdzie indziej zostaje tak, jak je zapisano |
| Sekret zapisany jawnie | Przyjmowany, więc pamiętaj, by użyć zmiennej | Odrzucany i wskazany w wyniku pull |
| Zmienna, która nie jest ustawiona | Serwer odmawia uruchomienia i ją wskazuje | Wpis jest odrzucany i wskazany w wyniku pull |
| Własne zmienne serwera (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Mogą być odczytane | Odrzucane, więc plik w git nigdy nie może ich odczytać |

Repozytorium jest bardziej rygorystyczne, bo wypychać do niego może więcej osób, niż może zmieniać serwer.

---

## Zmiana sekretu w aplikacji

Gdy wpis w git podaje sekret jako zmienną, aplikacja odrzuca nową wartość wpisaną na stronie tego obiektu, bo następny pull by ją cofnął. [Zmień zmienną](changing-a-secret.html) albo wpis w git.

Sekret pominięty we wpisie w git zachowuje wartość wpisaną w aplikacji.
