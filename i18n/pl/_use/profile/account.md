---
layout: default
title: Konto
parent: Twój profil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Konto
{: .no_toc }

Jako kto jesteś zalogowany
{: .fs-6 .fw-300 }

---

Widok Konto pokazuje, jako kto jesteś zalogowany i co decyduje o twoim dostępie. Od 7.12.0 ma trzy karty, każda to tabela tylko do odczytu jak jej lista w **Ustawienia > Dostęp**, pokazująca tylko ciebie:

- **Użytkownik**: twój wiersz listy użytkowników, z nazwą użytkownika, źródłem (konto lokalne, LDAP, Microsoft Entra ID lub OpenID Connect), e-mailem i ostatnim logowaniem.
- **Grupy**: grupy, które przychodzą z twoim logowaniem, np. `local/admins` lub `ldap/Domain Admins`.
- **Role**: [role](../repositories/roles.html) pasujące do tych grup i twojego użytkownika. Decydują, jakie formularze widzisz i jakie masz opcje.

Każda karta ma własny adres (`/profile/account/groups`, `/profile/account/roles`) oraz własne wyszukiwanie, kolumny i eksport, jak każda lista. Przed 7.12.0 widok był jedną kartą z wierszami.
