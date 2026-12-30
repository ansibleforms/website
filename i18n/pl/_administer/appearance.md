---
layout: default
title: "Wygląd"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Wygląd
{: .no_toc }

Wartości domyślne, nazwa, logo, ikona przeglądarki, linki nagłówka i etykiety obok logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: dopasuj wygląd instancji do swojej organizacji w **Ustawienia > Wygląd**, z opcją roli `showSettings`. Sama opcja roli `showAppearanceSettings` też otwiera te strony, razem z ogłoszeniami, bez reszty ustawień.

Strony tej grupy to **Wartości domyślne**, **Branding**, **Linki**, **Etykiety** i **Ogłoszenia**; ogłoszenia mają własną stronę, [Ogłoszenia](announcements.html). Od wersji 7.12.0 **Branding** zawiera nazwę, logo i ikonę na trzech kartach, **Nazwa**, **Logo** i **Ikona**; wcześniej każda z nich była osobną stroną. Zapisana wartość domyślna, nazwa, link lub etykieta pojawia się od razu w każdej otwartej przeglądarce.

Te ustawienia można też przechowywać w [config seedzie](seed/) lub w repozytorium, jako [konfigurację jako kod](repositories/config-as-code.html). Pole zadeklarowane w seedzie jest na swojej stronie tylko do odczytu.

---

## Wartości domyślne

**Wartości domyślne** określają, jak aplikacja wygląda dla użytkownika, który nie dokonał własnego wyboru w swoich [preferencjach](profile/preferences.html); własny wybór użytkownika zawsze wygrywa:

| Pole | Możliwości | Bez wyboru |
|---|---|---|
| **Domyślny motyw** | Zgodnie z przeglądarką, Jasny, Ciemny lub Kolor, z jednym z 12 kolorów dla Kolor | Zgodnie z przeglądarką (do wersji 7.2 Jasny) |
| **Domyślny język** | Języki aplikacji, zapisany w [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | angielski |
| **Domyślny widok formularzy** | Kafelki lub Lista, dla strony formularzy | Kafelki |
| **Domyślna szerokość menu** | Od 16 do 32 rem, dla lewych menu | 21 rem |
| **Domyślna strefa czasowa** | UTC, przeglądarka każdego użytkownika lub dowolna strefa według nazwy | UTC |
| **Domyślny format daty** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` lub `DD.MM.YYYY`, pokazany z dzisiejszą datą | `YYYY-MM-DD` |

Język jest zmienną środowiskową i działa bez restartu. Przy [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) ustawionym na `0` strona pokazuje go tylko do odczytu.

Szerokość menu dotyczy lewych menu użytkowników, którzy nie ustawili własnej, przeciągając krawędź lub w swoich [preferencjach](profile/preferences.html).

Od wersji 7.11.0 strona ma te same karty co preferencje profilu: najpierw **Motyw**, potem pozostałe w kolejności alfabetycznej ich tytułów w języku użytkownika, po polsku **Data i godzina** (strefa czasowa i format daty, z podglądem bieżącej godziny), **Język** i **Układ** (widok formularzy i szerokość menu). Jej pole wyszukiwania wyświetla trafienia pod nazwą każdej karty.

### Zgodnie z przeglądarką

Od wersji 7.3.0 **Zgodnie z przeglądarką** pokazuje każdemu użytkownikowi jasny lub ciemny motyw, o który prosi jego przeglądarka, i zmienia się razem z nią.

Jest to wartość domyślna, gdy nie wybrano domyślnego motywu, więc nowa instalacja podąża za przeglądarką. Najechanie na jeden z kolorów motywu **Kolor** pokazuje podgląd aplikacji w tym kolorze; poprzedni motyw wraca, gdy wskaźnik się oddali, a nic nie zostaje zapisane przed kliknięciem **Zapisz**.

---

## Nazwa

**Branding > Nazwa** przechowuje **Nazwę aplikacji**, widoczną na karcie przeglądarki i na stronie logowania. Gdy jest pusta, karta przeglądarki pokazuje `AnsibleForms`, a strona logowania nie pokazuje żadnej nazwy.

---

## Logo

**Branding > Logo** zastępuje logo AnsibleForms w nagłówku własnym obrazem, widocznym w każdym motywie:

| Zasada | Wartość |
|---|---|
| Typy | PNG, JPEG, WEBP, GIF i SVG |
| Największy plik | 900 KB |
| Rozmiar w nagłówku | Najwyżej 200 × 33 px, z zachowaniem proporcji |

Wybierz plik, obejrzyj jego podgląd w **Nowe logo**, a potem kliknij **Prześlij**. **Bieżące logo** pokazuje używane logo i rozmiar, w jakim wyświetla je nagłówek. **Usuń własne logo** przywraca logo domyślne, które dopasowuje się do motywu.

---

## Ikona

**Branding > Ikona** zastępuje ikonę AnsibleForms na karcie przeglądarki i w zakładkach:

| Zasada | Wartość |
|---|---|
| Typy | PNG, ICO, SVG, WEBP, GIF i JPEG |
| Największy plik | 256 KB |
| Najlepszy efekt | Kwadratowy obraz o wymiarach co najmniej 64 × 64 px lub plik SVG |

Wybierz plik, obejrzyj jego podgląd w **Nowa ikona**, a potem kliknij **Prześlij**; **Usuń własną ikonę** przywraca ikonę domyślną.

---

## Linki

**Linki** ustawiają linki nagłówka dla każdego zalogowanego użytkownika, w dwóch kartach.

**Wbudowane** ma przełącznik **Projektant**, zapisany w [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) i stosowany bez restartu. Po wyłączeniu projektant znika dla wszystkich: jego link, strona i API.

Od wersji 7.14.0 ma też przełącznik **Obserwowalność**, zapisany w [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), domyślnie włączony i również działający bez restartu. Po wyłączeniu:

- [Strony obserwowalności](observability/) znikają dla wszystkich, także dla adminów, a ich adresy nie są znajdowane.
- [Dziennik audytu](observability/audit-log.html) i [dziennik serwera](production/logs.html) zostają dla tych, którzy mogą je czytać, a link w nagłówku nazywa się **Dzienniki**.
- Do historii przechowywanej przez te strony nic nie jest dodawane. To, co zapisano wcześniej, jest usuwane po 90 dniach.
- API nadal odpowiada tym, którzy mają opcję roli.

**Własne** przechowuje twoje własne linki, np. do wiki, runbooka lub portalu wsparcia. **Dodaj link** dodaje wiersz z tymi polami:

| Pole | Znaczenie |
|---|---|
| **Ikona** | Ikona przed etykietą, wybrana z listy |
| **Etykieta** | Tekst linku, najwyżej 30 znaków |
| **Adres** | Witryna (`https://…`) lub strona aplikacji (`/forms/all`) |
| **Nowa karta** | Otwiera link w nowej karcie przeglądarki |

Przyciski wiersza go przesuwają: **→** umieszcza link wewnątrz linku powyżej, który wtedy otwiera się w nagłówku jako menu, **←** wyjmuje go z powrotem do nagłówka, a strzałki w górę i w dół go przesuwają (menu razem z linkami w środku). Menu nie potrzebuje własnego adresu.

Nagłówek mieści najwyżej 5 Twoich linków po wbudowanych i najwyżej 10 wewnątrz każdego menu.

---

## Etykiety

Etykiety obok logo mówią, która to instancja, na przykład PRODUCTION lub EU.

### Lista etykiet

Od wersji 7.3.0 **Ustawienia > Wygląd > Etykiety** przechowuje kilka etykiet obok logo w nagłówku, np. PRODUCTION i EU:

| Kolumna | Znaczenie |
|---|---|
| **Włączone** | Czy etykieta jest widoczna obok logo i na stronie logowania |
| **Etykieta** | Jej tekst, pokazany jako kolorowa pigułka w nagłówku |

Wiersze są w kolejności nagłówka. Kliknięcie wiersza albo **Edytuj** w menu wiersza otwiera stronę etykiety; menu wiersza ma też **Włącz** lub **Wyłącz**, zależnie od stanu, **Przenieś w górę** i **Przenieś w dół** do zmiany kolejności oraz **Usuń**.

Nagłówek i strona logowania pokazują włączone etykiety w ich kolejności. Powyżej trzech szare **+N** zbiera pozostałe w swojej podpowiedzi, a telefon pokazuje pierwszą etykietę i **+N**. Zapisana etykieta pojawia się od razu w każdej otwartej przeglądarce.

### Dodawanie etykiety

**Dodaj etykietę** otwiera okno z dwoma polami etykiety, oba wymagane:

| Pole | Znaczenie |
|---|---|
| **Etykieta** | Tekst etykiety, np. PRODUCTION, najwyżej 40 znaków |
| **Kolor** | Niebieski, zielony, bursztynowy, pomarańczowy, czerwony lub szary, jako okrągłe próbki; na początku czerwony |

Podgląd pokazuje nagłówek ze wszystkimi włączonymi etykietami i nową, w miarę jak ją wpisujesz. Nowa etykieta jest włączona i trafia za pozostałe. Jej strona ma jedną kartę, **Szczegóły**, z tymi samymi polami, jej miejscem wśród etykiet w polu **Kolejność** (najniższa pierwsza), przełącznikiem **Włączone** i podglądem, a wszystko zapisuje **Zapisz**.

### Etykieta środowiska z wersji 7.2

Do wersji 7.2 **Ustawienia > Wygląd > Środowisko** ustawiało jedną etykietę obok logo.

Przy jednej etykiecie PRODUCTION EU i PRODUCTION US czyta się tak samo, jako PRODUCTION, gdy kilka instancji jest otwartych obok siebie. Od wersji 7.3.0 aktualizacja robi z tej etykiety pierwszą pozycję listy, z jej tekstem, kolorem i informacją, czy była widoczna, a do wersji 7.13 stary adres **Środowisko** otwiera listę.

### Etykiety w config seedzie

Od wersji 7.3.0 [config seed](seed/) deklaruje etykiety w sekcji `labels`, każdą z tekstem i opcjonalnie z kolorem:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` to jedno z `blue`, `green`, `amber`, `orange`, `red` lub `grey`, a `position` ustala kolejność, od najniższej. Etykieta zadeklarowana w seedzie jest na swojej stronie tylko do odczytu, jak każdy [obiekt zarządzany](seed/managed-objects.html).
