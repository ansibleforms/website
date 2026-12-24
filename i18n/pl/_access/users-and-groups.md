---
layout: default
title: "Użytkownicy i grupy"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: c15f20cd26a116941913f8a9f532b25fb25d9503
---

# Użytkownicy i grupy
{: .no_toc }

Lokalni użytkownicy i grupy, obok nich użytkownicy i grupy LDAP i logowania jednokrotnego oraz blokowanie logowania
{: .fs-6 .fw-300 }

---

Dla administratorów: zarządzaj tym, kto może się logować, w **Ustawienia > Dostęp > Użytkownicy** i **Grupy**, z opcją roli `showSettings`. Od wersji 7.13.0 wystarcza sama [opcja](repositories/role-options.html) `showAccessSettings`, dla kont i grup, które nie mają więcej uprawnień niż ty.

Wbudowany admin, kolejność logowania i mapowanie ról kont lokalnych są opisane na stronie [Konta lokalne](authentication/local.html).

---

## Listy

Listy **Użytkownicy** i **Grupy** pokazują lokalnych użytkowników i grupy, a obok nich użytkowników i grupy LDAP i logowania jednokrotnego. Użytkownik lub grupa LDAP, Entra ID lub OIDC jest na liście od pierwszego logowania (lub odkąd grupa pojawiła się przy czyimś logowaniu) albo odkąd wymienia ich jakaś rola. Kolumna **Źródło** podaje, skąd pochodzi każdy wpis: lokalny, LDAP, Microsoft Entra ID lub OIDC. Od wersji 7.3.0 lista **Użytkownicy** ma też kolumnę **Ostatnie logowanie**, która podaje, kiedy każdy użytkownik logował się ostatnio.

Wiersz otwiera stronę swojego użytkownika lub grupy. **Dodaj użytkownika** i **Dodaj grupę** tworzą lokalnych. Od wersji 7.8.0 lokalnych użytkowników i lokalne grupy można też przechowywać w repozytorium git, zobacz [Konfiguracja jako kod](repositories/config-types.html#users-and-groups).

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Użytkownicy lokalni](users-and-groups/local-user.html) | Dodawanie użytkownika, jego strona i jego grupy |
| [Grupy lokalne](users-and-groups/local-group.html) | Dodawanie grupy, jej użytkownicy i jej role |
| [Zewnętrzni użytkownicy i grupy](users-and-groups/external.html) | Użytkownicy i grupy z LDAP, Entra ID i OIDC |
| [Blokowanie logowania](users-and-groups/blocking-a-sign-in.html) | Blokowanie dostępu użytkownika bez usuwania czegokolwiek |
| [Konta, które dają uprawnienia admina](users-and-groups/admin-accounts.html) | Użytkownicy i grupy, które może zmieniać tylko admin |
