---
layout: default
title: "Zastrzeżenie"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# Zastrzeżenie
{: .no_toc }

Warunki, które każdy użytkownik akceptuje raz przed użyciem aplikacji, zapisywane z tym, kto zaakceptował którą wersję i kiedy
{: .fs-6 .fw-300 }

---

Dla administratorów: poproś każdego użytkownika o akceptację warunków korzystania w **Ustawienia > Dostęp > Zastrzeżenie**, z opcją roli `showSettings` lub, od wersji 7.13.0, `showAccessSettings`.

---

## Jak to działa

Zastrzeżenie to tytuł, tekst i pole wyboru, przechowywane w numerowanych wersjach:

1. [Dodajesz wersję](disclaimer/versions.html#adding-a-version) ze swoim tekstem. Nikt jej jeszcze nie widzi.
2. [Włączasz ją](disclaimer/versions.html#enabling-a-version). Włączona jest najwyżej jedna wersja: ta, którą akceptują użytkownicy.
3. Każdy użytkownik [akceptuje ją raz](disclaimer/what-users-see.html), po zalogowaniu, a do tego czasu aplikacja nic więcej dla niego nie robi.
4. Każda [akceptacja](disclaimer/acceptances.html) jest zapisywana: kto, którą wersję, kiedy i skąd.

Gdy żadna wersja nie jest włączona, nikt nie jest o nic pytany.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Co widzą użytkownicy](disclaimer/what-users-see.html) | Okno dialogowe, kiedy wraca i co do tego czasu odpowiada API |
| [Wersje](disclaimer/versions.html) | Dodawanie, włączanie, zmienianie i usuwanie wersji |
| [Akceptacje](disclaimer/acceptances.html) | Kto zaakceptował i ponowne pytanie niektórych użytkowników |
| [W git](disclaimer/in-git.html) | Przechowywanie wersji w repozytorium lub w seedzie |

Od wersji 7.3.0 strona wyświetla każdą wersję, a każda wersja ma własną stronę. Do wersji 7.2 strona miała zamiast tego trzy karty (**Ogólne**, **Wersje** i **Akceptacje**); aktualizacja zachowuje każdą wersję.
