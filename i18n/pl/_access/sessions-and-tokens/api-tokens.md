---
layout: default
title: "Tokeny API"
parent: "Sesje i tokeny"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Tokeny API
{: .no_toc }

Kto może utworzyć token, jak długo jest ważny i czyje ma role
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: zdecyduj, którzy użytkownicy mogą tworzyć tokeny API, i miej je na oku. Jak użytkownik tworzy token, opisuje strona [Token API](../profile/api-token.html).

---

## Kto może go utworzyć

Decydują o tym dwie [opcje ról](../repositories/role-options.html). Od wersji 7.7.0 admini mają `allowApiTokens`, chyba że jedna z ich ról ją wyłącza; wszyscy inni potrzebują roli, która ją daje:

| Opcja roli | Na co pozwala |
|---|---|
| `allowApiTokens` | Tokeny API ważne przez określoną liczbę dni |
| `extendedTokenExpiration` | Razem z nią także tokeny, które nigdy nie wygasają |

Przyznawaj je tylko rolom, które potrzebują API w skryptach, na przykład roli do automatyzacji:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Admin nie może utworzyć tokenu dla kogoś innego: token zawsze tworzy jego własny użytkownik. Dla pipeline'u utwórz osobnego użytkownika lokalnego, tylko z potrzebnymi rolami, i zaloguj się jako ten użytkownik, aby utworzyć token.

---

## Jak długo jest ważny

Użytkownik wybiera liczbę dni, najwyżej [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (domyślnie `90`); dłuższe żądanie jest do niej skracane.

Token, który nigdy nie wygasa, jest ważny 50 lat i można go zakończyć jak każdy inny. Zmniejszenie `API_TOKEN_MAX_DAYS` nie skraca już utworzonych tokenów: unieważnij te, które są ważne zbyt długo.

---

## Co chroni jego tworzenie

Token API żyje dłużej niż sesja, z której powstał, więc do jego utworzenia nie wystarczy być zalogowanym:

| Zasada | Dlaczego |
|---|---|
| Użytkownik lokalny lub LDAP ponownie wpisuje hasło; użytkownik SSO ponownie loguje się u dostawcy, najwyżej 10 minut wcześniej | Pozostawionej otwartej przeglądarki nie da się zamienić w token na wiele miesięcy |
| Token API nie może utworzyć kolejnego | Token nie może przedłużyć własnej ważności |
| Token jest pokazywany raz | AnsibleForms nie może pokazać go ponownie: zgubiony token się unieważnia i tworzy nowy |

---

## Czyje ma role

Token API działa jako jego użytkownik, z rolami, które użytkownik ma teraz, a nie z tymi z dnia utworzenia. Zmiana dociera do niego w ciągu 30 sekund:

- **Rola** zmieniona w aplikacji lub w git.
- **Grupy użytkownika lokalnego**, tak jak ustawi je admin.
- **Grupy użytkownika LDAP lub SSO**, tak jak zapisało je jego ostatnie logowanie. Grupa zmieniona w katalogu dociera do tokenu, gdy użytkownik zaloguje się ponownie.

To, co robi z nim skrypt, trafia do audytu pod nazwą użytkownika. Token nie jest proszony o akceptację [zastrzeżenia](../disclaimer.html).

---

## Kto ma token

Karta **Tokeny API** na stronie użytkownika, w **Ustawienia > Dostęp > Użytkownicy**, wyświetla jego tokeny z datą utworzenia, wygaśnięcia i ostatniego użycia. Token, którego od dawna nikt nie używał, warto unieważnić przez **Unieważnij** w menu jego wiersza.
