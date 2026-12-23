---
layout: default
title: "Wcześniejsze kończenie"
parent: "Sesje i tokeny"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Wcześniejsze kończenie
{: .no_toc }

Wylogowanie użytkownika, unieważnienie tokenu lub zakończenie wszystkich sesji naraz
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: token zwykle kończy się, gdy wygaśnie. Te zdarzenia kończą go od razu, na każdym węźle aplikacji.

---

## Co kończy je wcześniej

Każde zdarzenie kończy jedno logowanie, jeden token API albo wszystko, co ma użytkownik:

| Zdarzenie | Co się kończy |
|-------|-----------|
| **Wyloguj** | Tylko to logowanie: jego token dostępu i token odświeżania. Inne przeglądarki i tokeny API użytkownika działają dalej |
| Zmiana hasła, przez użytkownika lub admina | Każda sesja i każdy token API użytkownika, na każdym urządzeniu |
| Wyłączenie przełącznika **Zezwól na logowanie** użytkownika albo usunięcie lokalnego użytkownika | Każda sesja i każdy token API użytkownika |
| **Zakończ sesje** na stronie [użytkownika zewnętrznego](../users-and-groups/external.html) (LDAP lub SSO) | Każda sesja i każdy token API użytkownika; może zalogować się ponownie, chyba że jest zablokowany |
| **Unieważnij** na tokenie API | Ten jeden token API |

Token dostawcy [uwierzytelniania JWT](../authentication/jwt.html) nie jest tokenem AnsibleForms: nie kończy go ani **Zakończ sesje**, ani unieważnienie. Wyłączenie **Zezwól na logowanie** użytkownika powoduje jego odrzucanie w ciągu 30 sekund; w przeciwnym razie jest ważny do wygaśnięcia ustalonego przez dostawcę.

---

## Którego użyć

Wybierz najmniejsze działanie, które wystarczy:

| Sytuacja | Co zrobić |
|---|---|
| Użytkownik zostawił gdzieś otwartą przeglądarkę | Użytkownik LDAP lub SSO: **Zakończ sesje**. Użytkownik lokalny: ustaw nowe hasło na jego stronie |
| Użytkownik odchodzi z firmy | Wyłącz **Zezwól na logowanie**: zobacz [Blokowanie logowania](../users-and-groups/blocking-a-sign-in.html) |
| Wyciekł token API | Użyj na nim **Unieważnij**, na karcie **Tokeny API** użytkownika, i utwórz nowy |
| Nie wiesz, co wyciekło | [Zakończ wszystkie sesje naraz](#ending-every-session-at-once) |

Na koncie wskazanym przez rolę admin może to zrobić tylko admin: zobacz [Konta, które dają uprawnienia admina](../users-and-groups/admin-accounts.html).

---

## Ze skryptu

Skrypt kończy własny token API, wylogowując się nim, na przykład na końcu pipeline'u:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

Skrypt admina wyświetla i unieważnia tokeny użytkownika albo kończy jego sesje tymi wywołaniami:

| Wywołanie | Co robi |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Wyświetla tokeny API użytkownika lokalnego, każdy z jego `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Unieważnia jeden z nich |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | Ta sama lista dla użytkownika zewnętrznego, ze źródłem `ldap`, `azuread` lub `oidc` |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Unieważnia jeden z nich |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Kończy każdą sesję i każdy token API użytkownika zewnętrznego |

---

## Kończenie wszystkich sesji naraz

Zmiana [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) kończy przy następnym starcie każdą sesję i każdy token API instancji. Wszyscy logują się ponownie, a każdy skrypt potrzebuje nowego tokenu API. Zobacz [Klucz podpisujący](signing-key.html).
