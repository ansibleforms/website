---
layout: default
title: "Sesje przeglądarki"
parent: "Sesje i tokeny"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sesje przeglądarki
{: .no_toc }

Jak sesja jest podtrzymywana, jak długo trwa i kiedy dociera do niej nowa rola
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: co dzieje się między zalogowaniem a wylogowaniem.

---

## Jak działa sesja

Logowanie, hasłem lub jednokrotne, daje przeglądarce dwa tokeny:

| Token | Do czego służy | Ważność |
|---|---|---|
| Token dostępu | Wysyłany z każdym żądaniem | Domyślnie `30m` |
| Token odświeżania | Pobiera nową parę tokenów, gdy token dostępu wygaśnie | Domyślnie `24h`, działa tylko raz |

1. Przeglądarka wysyła token dostępu z każdym żądaniem.
2. Gdy ten token wygaśnie, przeglądarka prosi o nową parę swoim tokenem odświeżania i ponawia żądanie. Użytkownik niczego nie zauważa.
3. Nowy token odświeżania jest znowu ważny przez pełny czas, więc używana sesja się nie kończy.
4. Przeglądarka nieużywana dłużej, niż ważny jest token odświeżania, wraca do strony logowania.

Tokeny są przechowywane w local storage przeglądarki: wszystkie karty współdzielą sesję, a zamknięcie przeglądarki jej nie kończy. Robi to **Wyloguj**.

---

## Jak długo trwa

Decydują o tym dwa ustawienia. Zmiana zapisana w **Ustawienia > System > Bezpieczeństwo**, na karcie **Tokeny** (**Ogólne**, na karcie **Uwierzytelnianie**, do wersji 7.13), działa bez restartu, dla tokenów wydanych od tej chwili:

| Ustawienie | Domyślnie | O czym decyduje |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Jak długo można używać przechwyconego tokenu dostępu i jak szybko nowa rola dociera do użytkownika |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Jak długo nieużywana przeglądarka pozostaje zalogowana |

Podaj jednostkę razem z liczbą: `15m`, `8h` lub `7d`. Sama liczba jest odczytywana jako milisekundy.

Na przykład to ustawienie wylogowuje przeglądarkę po ośmiu godzinach bez użycia, więc użytkownicy logują się raz każdego dnia pracy:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Token odświeżania i tak jest usuwany po 30 dniach przez [proces systemowy](../jobs/system-tasks.html) **Usuń wygasłe tokeny**. Dłuższe `ACCESS_TOKEN_REFRESH_EXPIRATION` utrzymuje więc nieużywaną przeglądarkę zalogowaną najwyżej przez 30 dni.

---

## Kiedy dociera do niej zmiana ról

Role i opcje ról sesji są ustalane od nowa za każdym razem, gdy przeglądarka dostaje nową parę tokenów:

| Co się zmieniło | Kiedy dociera do zalogowanego użytkownika |
|---|---|
| Rola, w aplikacji lub w git | Przy następnej nowej parze, czyli w czasie `ACCESS_TOKEN_EXPIRATION` |
| Grupy użytkownika lokalnego | Tak samo |
| Grupy użytkownika LDAP lub SSO, w jego katalogu lub u dostawcy | Przy jego następnym logowaniu, bo wtedy odczytywane są grupy |

Użytkownik, który nie może czekać, wylogowuje się i loguje ponownie. Aby od razu odebrać dostęp, [zakończ jego sesje](ending.html).
