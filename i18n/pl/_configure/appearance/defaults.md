---
layout: default
title: Wartości domyślne
parent: Wygląd
nav_order: 1
translated_from: 10ca7ddd084d519e1df311e9dad9d9a8943dda09
---

# Wartości domyślne
{: .no_toc }

Motyw, język, daty i szerokość menu dla osób, które nic nie wybrały
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wartości domyślne

**Wartości domyślne** określają, jak aplikacja wygląda dla użytkownika, który nie dokonał własnego wyboru w swoich [preferencjach](../profile/preferences.html); własny wybór użytkownika zawsze wygrywa:

| Pole | Możliwości | Bez wyboru |
|---|---|---|
| **Domyślny motyw** | Zgodnie z przeglądarką, Jasny, Ciemny lub Kolor, z jednym z 12 kolorów dla Kolor | Zgodnie z przeglądarką (do wersji 7.2 Jasny) |
| **Domyślny język** | Języki aplikacji, zapisany w [`DEFAULT_LANGUAGE`](../customization/server.html#env_DEFAULT_LANGUAGE) | angielski |
| **Domyślny widok formularzy** | Kafelki lub Lista, dla strony formularzy | Kafelki |
| **Domyślna szerokość menu** | Od 16 do 32 rem, dla lewych menu | 21 rem |
| **Domyślna strefa czasowa** | UTC, przeglądarka każdego użytkownika lub dowolna strefa według nazwy | UTC |
| **Domyślny format daty** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` lub `DD.MM.YYYY`, pokazany z dzisiejszą datą | `YYYY-MM-DD` |

Język jest zmienną środowiskową i działa bez restartu. Przy [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT) ustawionym na `0` strona pokazuje go tylko do odczytu.

Szerokość menu dotyczy lewych menu użytkowników, którzy nie ustawili własnej, przeciągając krawędź lub w swoich [preferencjach](../profile/preferences.html).

Od wersji 7.11.0 strona ma te same karty co preferencje profilu: najpierw **Motyw**, potem pozostałe w kolejności alfabetycznej ich tytułów w języku użytkownika, po polsku **Data i godzina** (strefa czasowa i format daty, z podglądem bieżącej godziny), **Język** i **Układ** (widok formularzy i szerokość menu). Jej pole wyszukiwania wyświetla trafienia pod nazwą każdej karty.

---

## Zgodnie z przeglądarką

Od wersji 7.3.0 **Zgodnie z przeglądarką** pokazuje każdemu użytkownikowi jasny lub ciemny motyw, o który prosi jego przeglądarka, i zmienia się razem z nią.

Jest to wartość domyślna, gdy nie wybrano domyślnego motywu, więc nowa instalacja podąża za przeglądarką. Najechanie na jeden z kolorów motywu **Kolor** pokazuje podgląd aplikacji w tym kolorze; poprzedni motyw wraca, gdy wskaźnik się oddali, a nic nie zostaje zapisane przed kliknięciem **Zapisz**.
