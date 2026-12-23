---
layout: default
title: "Ogłoszenia"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Ogłoszenia
{: .no_toc }

Komunikaty pod nagłówkiem dla wszystkich, np. o oknie serwisowym, każdy widoczny od swojego początku do końca
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: poinformuj wszystkich użytkowników o oknie serwisowym lub awarii w **Ustawienia > Wygląd > Ogłoszenia**.

Strona wymaga opcji roli `showSettings` lub `showAppearanceSettings`. Od wersji 7.3.0 jest to jedna lista, a każde ogłoszenie ma własną stronę i przełącznik Włączone.

---

## Gdzie się wyświetlają

Ogłoszenia wyświetlają się jako wiersz pod nagłówkiem każdej strony, każdemu zalogowanemu użytkownikowi, każde w kolorze swojego typu.

Kilka włączonych ogłoszeń może być widocznych naraz, najnowsze na górze. Strona logowania i formularz osadzony w innej witrynie nie pokazują żadnego.

Każde ma przycisk zamknięcia. Zamknięte ogłoszenie pozostaje zamknięte w tej karcie przeglądarki, dopóki karta nie zostanie zamknięta albo dopóki nie zmieni się jego treść lub data zakończenia. Zapisane ogłoszenie od razu trafia do wszystkich otwartych przeglądarek; ogłoszenie, które osiąga datę rozpoczęcia lub zakończenia, pojawia się w nich lub znika w ciągu minuty.

---

## Dodawanie ogłoszenia

**Dodaj ogłoszenie** otwiera dwuetapowy kreator. Krok **Komunikat** pyta o treść:

| Pole | Znaczenie |
|---|---|
| **Wiadomość** | Tekst, maksymalnie 500 znaków. Wymagane. |
| **Typ** | Kolor i ikona: niebieski dla Informacja (domyślnie), bursztynowy dla Ostrzeżenie, czerwony dla Zagrożenie |

Krok **Kiedy** pyta, kiedy ma się wyświetlać:

| Pole | Znaczenie |
|---|---|
| **Data rozpoczęcia** | Od tej chwili ogłoszenie jest widoczne. Pozostaw puste, aby pokazać je od razu. |
| **Data zakończenia** | W tej chwili ogłoszenie zostaje ukryte i usunięte. Pozostaw puste, aby zostało, dopóki go nie usuniesz. |

Data zakończenia musi przypadać po dacie rozpoczęcia i leżeć w przyszłości.

---

## Lista

**Ustawienia > Wygląd > Ogłoszenia** wyświetla wszystkie ogłoszenia, które się jeszcze nie zakończyły, z tymi kolumnami:

| Kolumna | Znaczenie |
|---|---|
| **Włączone** | Czy wyświetla się pod nagłówkiem od początku do końca (od wersji 7.3.0) |
| **Wiadomość** | Tekst pod nagłówkiem |
| **Typ** | Informacja, Ostrzeżenie lub Zagrożenie |
| **Data rozpoczęcia** | Kiedy zaczyna się wyświetlać; `–`, gdy wyświetla się od razu |
| **Data zakończenia** | Kiedy się kończy; `–`, gdy wyświetla się do usunięcia |
| **Utworzone przez** | Kto je dodał |

Kliknięcie wiersza albo **Edytuj** w menu wiersza otwiera stronę ogłoszenia. W menu są też **Włącz** lub **Wyłącz** oraz **Usuń**.

Po upływie daty zakończenia ogłoszenie jest usuwane: na liście zostają tylko te nadchodzące i te, które są właśnie widoczne.

---

## Strona ogłoszenia

Od wersji 7.3.0 każde ogłoszenie otwiera się na własnej stronie, pod adresem `/settings/announcements/<id>`, z jedną kartą, **Szczegóły**.

Zawiera treść, typ, daty rozpoczęcia i zakończenia oraz przełącznik **Włączone**, a wszystko zapisuje **Zapisz**. **Usuń** usuwa ogłoszenie. Tytuł strony nazywa je pierwszymi znakami jego treści.

---

## Włączanie i wyłączanie ogłoszenia

Od wersji 7.3.0 każde ogłoszenie włącza się i wyłącza osobno, jego przełącznikiem **Włączone**.

Nowe ogłoszenie jest włączone. **Wyłącz** w menu jego wiersza od razu ukrywa je pod nagłówkiem, ale zostawia na liście, a **Włącz** znów je pokazuje od daty rozpoczęcia do daty zakończenia. Przełącznik **Włączone** na jego stronie robi to samo po zapisaniu przyciskiem **Zapisz**.

---

## Ogłoszenia jako kod

Od wersji 7.8.0 [config seed](seed/) może deklarować ogłoszenia w sekcji `announcements`, a repozytorium może je przechowywać na potrzeby [konfiguracji jako kodu](repositories/config-as-code.html).

Ogłoszenie ma tam także nazwę, po której jest rozpoznawane. Format opisuje [Etykiety i ogłoszenia](repositories/config-types.html#labels-and-announcements). Ogłoszenie zadeklarowane w seedzie nadal można edytować w aplikacji, a następne zastosowanie zapisuje ponownie wartości z seeda tam, gdzie się różnią.

---

## Przełącznik Pokaż ogłoszenia z wersji 7.2

Do wersji 7.2 karta **Ogólne** miała przełącznik **Pokaż ogłoszenia**, który włączał lub wyłączał wszystkie naraz.

Od wersji 7.3.0 tego przełącznika już nie ma. Jeśli był wyłączony, aktualizacja wyłącza wszystkie ogłoszenia, żeby żadne nie zaczęło się wyświetlać: włącz ponownie te, które chcesz.
