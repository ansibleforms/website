---
layout: default
title: "Grupy lokalne"
parent: "Użytkownicy i grupy"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Grupy lokalne
{: .no_toc }

Dodawanie grupy, jej użytkownicy i jej role
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: nadaj te same role kilku użytkownikom lokalnym naraz.

---

## Dodawanie grupy

Od wersji 7.8.0 **Dodaj grupę** otwiera trzyetapowy kreator **Nowa grupa**: **Szczegóły** (nazwa i opis), **Użytkownicy** (użytkownicy lokalni, których należy dodać do grupy) i **Role** (role, które grupa ma otrzymać, aby mieli je jej użytkownicy). Wymagana jest tylko nazwa. **Zapisz** na ostatnim etapie tworzy grupę, a potem dodaje użytkowników i nadaje role: to, co się nie uda, jest wymienione w komunikacie, a grupa zostaje.

---

## Strona grupy

Strona grupy, `/settings/groups/<id>`, ma te karty:

| Karta | Co pokazuje |
|---|---|
| **Szczegóły** | Nazwę i opis |
| **Użytkownicy** | Użytkowników w grupie; **Dodaj użytkownika** dodaje jednego, menu wiersza lub pola wyboru usuwają |
| **Role** | Role, które wskazują grupę; **Dodaj rolę** nadaje jej rolę, **Usuń z roli** ją odbiera |
| **Formularze** | Formularze, które otwierają te role |

Grupy z użytkownikami nie można usunąć: najpierw usuń z niej użytkowników. Grupy `admins` nigdy nie można usunąć ani zmienić jej nazwy.
