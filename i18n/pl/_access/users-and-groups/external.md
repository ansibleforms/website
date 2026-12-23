---
layout: default
title: "Zewnętrzni użytkownicy i grupy"
parent: "Użytkownicy i grupy"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Zewnętrzni użytkownicy i grupy
{: .no_toc }

Użytkownicy i grupy z LDAP, Entra ID i OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: zewnętrzni użytkownicy i zewnętrzne grupy pochodzą z LDAP, Entra ID lub OIDC. Ta strona mówi, co aplikacja o nich przechowuje.

---

## Strona użytkownika zewnętrznego

Użytkownik LDAP, Entra ID lub OIDC ma swoją stronę pod `/settings/users/<source>/<name>`, ze źródłem `ldap`, `azuread` lub `oidc`, np. `/settings/users/ldap/jdoe`. Pokazuje ona, tylko do odczytu, to, co zapisano przy ostatnim logowaniu użytkownika, bo to katalog lub dostawca tożsamości decyduje, kim jest użytkownik i jakie ma grupy. Zmienić można tu tylko przełącznik **Zezwól na logowanie** i role.

Jej karty są takie jak u użytkownika lokalnego. **Szczegóły** zawierają przełącznik **Zezwól na logowanie**, nazwę użytkownika, źródło, imię i nazwisko, e-mail, czas, kiedy użytkownik został pierwszy raz zauważony, i jego ostatnie logowanie. Przełącznik zapisuje się przyciskiem **Zapisz**. **Grupy** wyświetlają grupy z ostatniego logowania. **Role** wyświetlają role użytkownika, z **Dodaj rolę** oraz **Usuń z roli** dla tych, które wskazują samego użytkownika. **Tokeny API** wyświetlają tokeny API użytkownika, a **Unieważnij** od razu kończy jeden z nich.

---

## Kończenie sesji i zapominanie użytkownika

W prawym górnym rogu **Zakończ sesje** od razu wylogowuje użytkownika wszędzie. **Zapomnij** usuwa rekord, który wraca przy jego następnym logowaniu; jego zadania, zapisane zadania i harmonogramy zostają. Zablokowanego użytkownika nie można zapomnieć, bo pozwoliłoby mu to znów się zalogować: serwer odpowiada `409`, więc najpierw zezwól mu na logowanie. Użytkownik widoczny na liście tylko dlatego, że wskazuje go rola, nie ma jeszcze rekordu, więc nie ma czego zapominać.

Grupy tego rekordu to też grupy, z którymi działa sesja użytkownika, odczytywane na bieżąco. Zapomnienie zalogowanego użytkownika zostawia go bez grup i bez ról, które te grupy dają, dopóki nie zaloguje się ponownie.

---

## Strona grupy zewnętrznej

Grupa zewnętrzna ma swoją stronę pod `/settings/groups/<source>/<name>`, z kartami **Szczegóły**, **Użytkownicy** (użytkownicy zauważeni w niej przy ostatnim logowaniu), **Role** i **Formularze**. Jest tylko do odczytu, poza rolami: **Dodaj rolę** i **Usuń z roli** na karcie **Role** zmieniają to, które role wskazują grupę.
