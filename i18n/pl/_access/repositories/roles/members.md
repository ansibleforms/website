---
layout: default
title: "Kto dostaje rolę"
parent: "Role"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Kto dostaje rolę
{: .no_toc }

Wskazywanie w roli użytkowników i grup, lokalnych lub zewnętrznych
{: .fs-6 .fw-300 }

---

Dla adminów: jak rola znajduje swoich członków, według źródła i nazwy.

Rola wskazuje swoich członków po źródle i nazwie, a użytkownik dostaje każdą rolę, która wskazuje jego lub jedną z jego grup.

| Prefiks | Wskazuje | Mapowanie |
|---|---|---|
| `local/` | Lokalnego użytkownika lub grupę | [Konta lokalne](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Użytkownika LDAP po nazwie użytkownika, grupę po CN, z rozróżnianiem wielkości liter | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Użytkownika Microsoft Entra ID po UPN, grupę po identyfikatorze obiektu (zalecane) lub nazwie wyświetlanej | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Użytkownika OIDC po `preferred_username`, grupę tak, jak podaje ją claim grup dostawcy | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, prefiks Entra ID sprzed 7.3, nadal działa tak samo jak `entraid/`, jest przestarzały i zostanie usunięty w 8.0; aplikacja zapisuje `entraid/`. Token bearer [JWT](../../authentication/jwt.html) jest dopasowywany jak logowanie OIDC. Jak logowanie znajduje grupy użytkownika, opisuje [Od użytkownika do ról](../../authentication/#from-user-to-roles), a widoki [Konto](../../profile/account.html) i [Uprawnienia](../../profile/permissions.html) profilu pokazują każdemu użytkownikowi, co dostał.
