---
layout: default
title: "Konta, które dają uprawnienia admina"
parent: "Użytkownicy i grupy"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Konta, które dają uprawnienia admina
{: .no_toc }

Użytkownicy i grupy, które może zmieniać tylko admin
{: .fs-6 .fw-300 }

---

Dla administratorów, którzy dają `showSettings` lub, od wersji 7.13.0, `showAccessSettings` użytkownikom bez roli admin.

[Rola admin](../repositories/roles/admin-and-default.html#the-admin-role) wskazuje lokalne grupy i lokalnych użytkowników, więc tylko admin może zmieniać konta i grupy, które ona wskazuje. Od wersji 7.6.0 to samo dotyczy każdej innej roli z [opcją `admin`](../repositories/role-options.html): poniżej rola admin oznacza je wszystkie. Użytkownik z `showSettings`, ale bez roli admin, nie może zmienić, zablokować ani usunąć lokalnego konta wskazanego przez rolę admin (bezpośrednio lub przez jedną z jego grup), zmienić jego grup, ustawić mu hasła ani unieważnić jego tokenów API. Nie może też utworzyć, przemianować ani usunąć grupy wskazanej przez rolę admin ani dodać do niej użytkownika. To samo dotyczy użytkownika LDAP lub SSO, który dostaje rolę admin: zablokować go, zakończyć jego sesje, zapomnieć go i unieważnić jego tokeny API może tylko admin. Na takie żądanie serwer odpowiada `403`.

Użytkownik z `showAccessSettings`, ale bez `showSettings`, jest ograniczony jeszcze bardziej: może zmieniać tylko konta i grupy, które nie mają więcej uprawnień niż on sam, niezależnie od tego, czy należą do admina.
