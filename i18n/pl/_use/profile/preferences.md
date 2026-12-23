---
layout: default
title: "Preferencje"
parent: "Twój profil"
nav_order: 2
translated_from: 89502d773e4c3c8559cc71c6f8f4f4a1199408ec
---

# Preferencje
{: .no_toc }

Język, motyw, daty i szerokość menu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Preferencje

Widok Preferencje zmienia to, jak AnsibleForms wygląda dla ciebie. Każdy wybór jest zapisywany w przeglądarce, w której go dokonujesz, więc inna przeglądarka lub komputer zaczyna od ustawień domyślnych.

| Ustawienie | Opcje | Można ustawić także |
|---|---|---|
| Język | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (japoński), 简体中文 (chiński uproszczony) | flagą w nagłówku |
| Motyw | Zgodnie z przeglądarką, Jasny, Ciemny lub Kolor (nagłówek w wybranym przez ciebie kolorze) | ikoną słońca w nagłówku |
| Widok formularzy | Kafelki lub Lista | przyciskiem na stronie Formularze |
| Szerokość menu | Od 16 do 32 rem | przeciągnięciem krawędzi menu |
| Strefa czasowa | UTC, strefa tej przeglądarki lub dowolna strefa według nazwy | tylko tutaj |
| Format daty | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` lub `DD.MM.YYYY` | tylko tutaj |

Od wersji 7.11.0 widok jest podzielony na karty, każda pod własnym adresem (`/profile/preferences/<tab>`): najpierw **Motyw**, potem pozostałe w kolejności alfabetycznej ich tytułów w twoim języku, po polsku **Data i godzina** (strefa czasowa i format daty), **Język** i **Układ** (widok formularzy i szerokość menu, pod `/profile/preferences/appearance`). Pole wyszukiwania nad nimi wyświetla pasujące ustawienia pod nazwą ich karty. Wybór pozostaje szkicem do kliknięcia **Zapisz**, a opuszczenie widoku z niezapisaną zmianą wywołuje pytanie.

**Zgodnie z przeglądarką** przełącza motyw na jasny lub ciemny tak jak przeglądarka i zmienia się razem z nią. Od wersji 7.3.0 jest to motyw domyślny, chyba że administrator wybierze inny. Najechanie na kolor motywu **Kolor**, tutaj lub w menu motywu w nagłówku, pokazuje podgląd aplikacji w tym kolorze, a poprzedni motyw wraca, gdy wskaźnik opuści paletę; nic się nie zmienia aż do kliknięcia.

---

## Lewe menu

Od wersji 7.11.0 lewe menu Projektanta, Ustawień, Zadań i profilu oraz lista kategorii na stronie formularzy można poszerzać, zwężać i ukrywać.

Przeciągnij prawą krawędź lewego menu, aby nadać mu szerokość od 16 do 32 rem, 21 rem, chyba że administrator ustawił inną wartość domyślną: każde lewe menu przyjmuje nową szerokość. Dwukrotne kliknięcie krawędzi przywraca szerokość domyślną.

Przycisk menu, trzy kreski przed logo w nagłówku, ukrywa lewe menu i pokazuje je z powrotem. Po najechaniu jego kreski zmieniają się w strzałkę wskazującą, dokąd kliknięcie przeniesie menu: w lewo, gdy jest widoczne, w prawo, gdy jest ukryte. Przycisk pojawia się tylko na stronach z lewym menu i od szerokości tabletu wzwyż, bo na telefonie menu jest nad stroną.

Szerokość oraz to, czy menu jest ukryte, są zapisywane w tej przeglądarce, tak jak inne preferencje.

---

## Powiadomienia na pulpicie

Od wersji 7.12.0 powiadomienia na pulpicie mają własny widok, **Profil > Powiadomienia**, opisany na stronie [Powiadomienia](notifications.html); wcześniej były tu kartą.

---

## Strefa czasowa

Daty i godziny w całym AnsibleForms są wyświetlane w wybranej przez ciebie strefie czasowej. Dotyczy to czasu rozpoczęcia i zakończenia zadań, dziennika audytu, strony stanu, kopii zapasowych, zapisanych zadań i wygaśnięcia tokenu API. Po zapisaniu nowa strefa czasowa od razu obowiązuje na każdej stronie, bez przeładowania. Po godzinie widać krótką nazwę strefy, na przykład `2026-10-12 09:00:00 CEST`.

Dopóki jej nie wybierzesz, obowiązuje strefa czasowa ustawiona przez administratora dla wszystkich (**Ustawienia > Wygląd > Wartości domyślne**, zobacz [Wygląd](../appearance.html)), czyli **UTC**, jeśli jej nie zmieniono. **Ta przeglądarka** podąża za strefą czasową twojego komputera, a lista zawiera każdą strefę według nazwy, np. `Europe/Madrid`. Karta pokazuje bieżący czas w wybranej strefie i formacie.

---

## Format daty

Format daty określa, jak wygląda część daty w każdej dacie; każda opcja jest pokazana z dzisiejszą datą: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` lub `DD.MM.YYYY`. Dopóki go nie wybierzesz, obowiązuje domyślny format daty administratora, czyli `YYYY-MM-DD`, jeśli go nie zmieniono. Podobnie jak pozostałe ustawienia jest przechowywany w tej przeglądarce.

---

## Co zachowuje czas serwera

Dwa wyjątki zachowują własny czas serwera:

- **Log serwera i wynik zadań** to tekst zawierający czasy, które zapisał w nich serwer.
- **Czasy wprowadzane przez ciebie**, np. kiedy ma się uruchomić zaplanowane zadanie, oraz harmonogramy cron działają tak jak dotąd.
