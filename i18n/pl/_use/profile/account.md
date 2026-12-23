---
layout: default
title: "Konto i hasło"
parent: "Twój profil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Konto i hasło
{: .no_toc }

Jako kto jesteś zalogowany i jak zmienić hasło konta lokalnego
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego użytkownika: widoki **Konto** i **Hasło** twojego [profilu](./).

---

## Konto

Widok Konto pokazuje, jako kto jesteś zalogowany i co decyduje o twoim dostępie. Od wersji 7.12.0 ma trzy karty, każda to tabela jak jej lista w **Ustawienia > Dostęp**, pokazująca tylko ciebie:

- **Użytkownik**: twój wiersz z listy użytkowników, z nazwą użytkownika, źródłem (konto lokalne, LDAP, Microsoft Entra ID lub OpenID Connect), adresem e-mail i ostatnim logowaniem. Kliknięcie go otwiera twoją własną stronę, na której zmieniasz swój opis i, dla konta lokalnego, adres e-mail, na który AnsibleForms wysyła ci maile. Adres e-mail konta LDAP, Entra ID lub OpenID Connect pochodzi z jego katalogu przy każdym logowaniu.
- **Grupy**: grupy, które przychodzą z twoim logowaniem, np. `local/admins` lub `ldap/Domain Admins`.
- **Role**: [role](../repositories/roles.html) pasujące do tych grup i twojego użytkownika. Decydują, jakie formularze widzisz i jakie masz opcje.

Każda karta ma własny adres (`/profile/account/groups`, `/profile/account/roles`) oraz własne wyszukiwanie, kolumny i eksport, jak każda lista. Przed 7.12.0 widok był jedną kartą z wierszami.

---

## Hasło

Wpisz obecne hasło i dwukrotnie nowe, a następnie kliknij **Zmień hasło**. Kończy to wszystkie twoje sesje, więc logujesz się ponownie nowym hasłem.

Konta LDAP, Entra ID i OpenID Connect zmieniają hasło u swojego dostawcy.
