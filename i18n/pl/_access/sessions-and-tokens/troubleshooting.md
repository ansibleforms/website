---
layout: default
title: "Rozwiązywanie problemów"
parent: "Sesje i tokeny"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Rozwiązywanie problemów
{: .no_toc }

Użytkownicy wylogowywani zbyt wcześnie i skrypty dostające odpowiedź 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: zacznij od tego, co widzi użytkownik lub skrypt.

---

## Użytkownicy są wylogowywani zbyt wcześnie

| Kiedy to się dzieje | Dlaczego | Co zrobić |
|---|---|---|
| Po każdym restarcie | `ACCESS_TOKEN_SECRET` nie jest ustawiony, więc każdy start tworzy nowy klucz | [Ustaw go](signing-key.html#setting-it) |
| Po nocy lub weekendzie | Przeglądarka była nieużywana dłużej, niż ważny jest token odświeżania | Zwiększ [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| Od czasu do czasu, przy kilku węzłach kontrolera | Węzły nie mają tego samego `ACCESS_TOKEN_SECRET` | Nadaj wszystkim ten sam |
| Zaraz po zmianie hasła | Nowe hasło kończy każdą sesję, także tę | Nic: zaloguj się nowym hasłem |
| W ciągu sekund lub minut od każdego zalogowania | Czas ważności bez jednostki, odczytywany jako milisekundy | Napisz `30m` lub `24h`, a nie samą liczbę |

---

## Skrypt dostaje odpowiedź 401

Token nie jest przyjmowany. Sprawdź kolejno:

1. **Wygasł lub został zakończony.** Nie ma go wtedy już na karcie **Tokeny API** użytkownika: utwórz nowy.
2. **Użytkownik zmienił hasło lub został zablokowany.** Jedno i drugie kończy wszystkie jego tokeny API.
3. **`ACCESS_TOKEN_SECRET` się zmienił** albo nie jest ustawiony, a aplikacja została uruchomiona ponownie. Karta może nadal wyświetlać token.
4. **Nagłówek jest błędny.** Powinien brzmieć `Authorization: Bearer <token>`, w jednym wierszu.

---

## Utworzenie tokenu jest odrzucane

| Komunikat | Dlaczego |
|---|---|
| `Your role does not allow API tokens` | Żadna z ról użytkownika nie daje `allowApiTokens` albo jedna z nich ustawia ją na `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Użytkownik SSO nie potwierdził tożsamości u dostawcy w ciągu ostatnich 10 minut. Wylogowanie i ponowne zalogowanie nie wystarczy: użyj **Nowy token** w profilu, który ponownie prosi dostawcę o logowanie |
| `An API token cannot make another API token` | Żądanie wysłano z tokenem API lub z tokenem [dostawcy JWT](../authentication/jwt.html) zamiast z sesji |

---

## Odpowiedzią jest 429

Zbyt wiele logowań się nie powiodło albo z jednego adresu przyszło zbyt wiele żądań logowania: konto lub adres jest przez pewien czas wstrzymywany. Limity opisuje strona [Utwardzanie](../security/hardening.html).
