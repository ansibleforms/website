---
layout: default
title: "W git"
parent: "Zastrzeżenie"
nav_order: 4
translated_from: 8e9960b1f3abd3b45a3576a3ef1ca7db07a10c89
---

# W git
{: .no_toc }

Przechowywanie wersji zastrzeżenia w repozytorium lub w seedzie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od wersji 7.8.0 teksty mogą być przechowywane w git i przeglądane jak każdy inny plik. To, kto je zaakceptował, pozostaje tylko w aplikacji.

---

## Gdzie je zapisać

Oba miejsca przyjmują te same elementy:

| Miejsce | Klucz | Więcej informacji |
|---|---|---|
| Repozytorium z `use_for_disclaimer` | `controller_disclaimer:` | [Konfiguracja jako kod](../repositories/config-as-code.html) i jej typ [Zastrzeżenie](../repositories/config-types.html#disclaimer) |
| Config seed | `disclaimer:`, a jego wersje w `items:` | [Przykład](../seed/example.html) |

Na przykład w repozytorium:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## Pola

Wersję rozpoznaje się po numerze, więc nigdy nie zmieniaj numeru wersji, która jest już używana:

| Pole | Znaczenie |
|---|---|
| `version` | Jej numer, od 1. Wymagane |
| `title`, `text`, `checkbox_label` | Co pokazuje okno dialogowe: tytuł i etykieta mają najwyżej 200 znaków, tekst najwyżej 20000 |
| `enabled` | Czy użytkownicy akceptują tę wersję; najwyżej jedna wersja |
| `ask_again` | Przy zmienionym tytule, tekście lub etykiecie `true` pyta ponownie każdego, kto ją zaakceptował |

---

## Zmiana tekstu w git

To, co zapisać, zależy od tego, kogo zapytać ponownie:

| Co chcesz osiągnąć | Co zmienić |
|---|---|
| Poprawić literówkę i nikogo nie pytać ponownie | Tekst wersji |
| Zmienić tekst i zapytać wszystkich ponownie | Tekst, z `ask_again: true` |
| Wprowadzić nowe warunki i zachować zapis starych | Dodaj wpis z następnym numerem `version` i `enabled: true`, a w starym ustaw `enabled: false` |
