---
layout: default
title: "Edytowanie ról w aplikacji"
parent: "Role"
nav_order: 5
translated_from: ea5195e8d27a358197018b067109d82e927fea72
---

# Edytowanie ról w aplikacji
{: .no_toc }

Strona Role, jej kreator i kto może zmieniać role
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla adminów: dodawanie i zmienianie ról bez dotykania pliku.

Role edytuje się w **Ustawienia > Dostęp > Role**, a przy zapisie trafiają z powrotem tam, skąd są odczytywane.

---

## Dodawanie roli

**Dodaj rolę** otwiera kreator **Nowa rola**, od wersji 7.8.0 w czterech krokach:

| Etap | O co pyta |
|---|---|
| **Szczegóły** | Nazwa, unikalna wśród ról, i opis. **Dalej** czeka na nazwę, której nie ma żadna inna rola |
| **Uprawnienia** | [Opcje ról](../role-options.html) w pięciu grupach, zaczynając od wartości domyślnych dla wszystkich |
| **Użytkownicy** | Użytkownicy wskazani w roli, każdy wybrany przez **Dodaj użytkownika** |
| **Grupy** | Grupy wskazane w roli, każda wybrana przez **Dodaj grupę** |

**Zapisz** w ostatnim kroku dodaje rolę i zapisuje role; gdy zapis zostanie odrzucony, kreator pozostaje otwarty i nic nie jest dodawane. Wiersz listy otwiera stronę roli z kartami **Szczegóły** (nazwa, opis i uprawnienia), **Użytkownicy**, **Grupy** i **Formularze**. **Szczegóły** zapisuje się przyciskiem **Zapisz**; dodanie lub usunięcie użytkownika albo grupy jest zapisywane od razu. **Dodaj rolę** jest wyłączony, dopóki ról nie można zapisać ze strony, na przykład gdy pochodzą z szablonu ytt.

---

## Kto może je zmieniać

Użytkownik z opcją roli `showSettings` zmienia role; z samą `showAccessSettings`, od wersji 7.13.0, są one tylko do odczytu. Tylko administrator zmienia to, kto jest administratorem, przez rolę `admin` lub rolę z opcją `admin`, albo odbiera opcję administratorom. Żaden zapis nie może odebrać zapisującemu go administratorowi uprawnień administratora, logowania (`allowLogin`) ani ustawień (`showSettings`). Zapis jest odrzucany, dopóki ktoś trzyma [blokadę projektanta](../../designer/lock.html).

---

## Z repozytorium

Z repozytorium dla ról zapis zapisuje tylko zmienione role, każdą do jej własnego pliku, z zachowaniem komentarzy i innych wpisów, a zmiana czeka na **Push** repozytorium. Jest odrzucany, dopóki repozytorium nie jest sklonowane, dopóki jego role są szablonem ytt albo dopóki git zawiera rolę, którą aplikacja odrzuca: najpierw popraw ją w git.
