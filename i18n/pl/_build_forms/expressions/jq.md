---
layout: default
title: "Zapytania jq"
parent: "Wyrażenia"
nav_order: 7
translated_from: d10fb959ea0428b98544ec1074ecbaf377bb2e19
---

# Zapytania jq
{: .no_toc }

Przekształcanie danych za pomocą jq, łącznie z funkcjami wbudowanymi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Uruchomienie zapytania JSON (jq) na obiekcie

Przekształć obiekt, na przykład wartość innego pola, wyrażeniem jq:

```javascript
fn.fnJq($(settings),'.mapping | keys')

// output : a full json object taken from another field called "settings", converted by jq

// fn.fnJq(object, jq)
// - object, for example read from rest or yaml file
// - jq-expression : a jq-expression (https://jqplay.org)
// - wrap the result in fn.fnSort to order it
```

Od wersji 7.3.0 filtr jq działa najwyżej [`JQ_TIMEOUT_SECONDS`](../customization/security.html#env_JQ_TIMEOUT_SECONDS) (domyślnie 30) zanim zostanie zatrzymany, a jego wynik jest ograniczony do 64 MB. Dotyczy to `fn.fnJq` oraz wyrażenia jq w funkcjach REST, plików, poświadczeń i zapytań do bazy danych.

Filtr musi dawać jedną wartość: `.[].name` daje kilka, które wracają jako jeden tekst. Umieść je w tablicy, `[.[].name]`.

Od wersji 7.13.0 obraz używa jq 1.8.2, które zmienia kilka funkcji:

- **Nowe**: `trim`, `ltrim` i `rtrim` usuwają spacje wokół tekstu, `trimstr("x")` usuwa tekst z obu końców, a `toboolean` zamienia `"true"` lub `"false"` na wartość logiczną.
- **Bardziej rygorystyczne**: `tonumber` odrzuca tekst ze spacjami wokół liczby, więc pisz `trim | tonumber`. `ltrimstr` i `rtrimstr` kończą się błędem na wartości, która nie jest tekstem.

---

## Wbudowane funkcje JQ

Funkcje REST, plików, poświadczeń, zapytań do bazy danych i SSH przyjmują zapytanie JSON (jq), które przekształca obiekty i tablice.
Przy przetwarzaniu danych może być potrzebna zamiana bajtów na KB, MB lub GB albo zaokrąglanie liczb.
Do tego celu AnsibleForms zawiera kilka własnych funkcji jq:

- **fn2KB**: bajty na KB
- **fn2MB**: bajty na MB
- **fn2GB**: bajty na GB
- **fnRound0**: zaokrąglenie do 0 miejsc po przecinku
- **fnRound1**: zaokrąglenie do 1 miejsca po przecinku
- **fnRound2**: zaokrąglenie do 2 miejsc po przecinku
- **fnRound**: zaokrąglenie do 2 miejsc po przecinku

```javascript
fn.fnRestBasic('get','https://youruri','','CREDS',
  '[.records[] | {"Available Capacity":.storage_capacity.available | fn2GB | fnRound }]')
// note you need to pipe into the functions
```

Możesz też dodać własne funkcje jq, zobacz [Własne funkcje](remote.html#your-own-functions). Właściwość pola `jq` przekształca tylko wynik `query`: w polu z `expression` przekaż jq do funkcji.
