---
layout: default
title: "Twój profil"
nav_order: 7
has_children: true
has_toc: false
description: "Twoje konto, preferencje, powiadomienia, hasło, uprawnienia, zatwierdzenia i tokeny API"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# Twój profil
{: .no_toc }

Twoje konto, preferencje, powiadomienia, hasło, uprawnienia, zatwierdzenia i tokeny API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego użytkownika: twoje własne konto, preferencje, powiadomienia, hasło, uprawnienia, zatwierdzenia i tokeny API.

Profil otwierasz z awatara w prawym górnym rogu: **Profil**.

---

## Otwieranie widoku

Lewe menu wymienia widoki profilu w kolejności alfabetycznej. Każdy widok ma własny adres, więc możesz linkować do niego bezpośrednio:

| Widok | Adres |
|---|---|
| Konto | `/profile/account` |
| Tokeny API | `/profile/token` |
| Zatwierdzenia | `/profile/approvals` |
| Powiadomienia | `/profile/notifications` |
| Hasło | `/profile/password` |
| Uprawnienia | `/profile/permissions` |
| Preferencje | `/profile/preferences` |

Sam `/profile` otwiera pierwszy widok menu. Widoki, na które nie pozwalają twoje role, są ukryte; ich adres otwiera wtedy pierwszy widok. **Tokeny API** są widoczne tylko wtedy, gdy jedna z twoich ról ma opcję roli `allowApiTokens`, a **Powiadomienia** tylko wtedy, gdy jedna z nich ma `showJobs`.

**Zatwierdzenia** i **Powiadomienia** są nowe w wersji 7.12.0. **Zatwierdzenia** przekazuje twoje zatwierdzenia komuś innemu, gdy cię nie ma: zobacz [Delegowanie zatwierdzeń](approvals/delegating.html).

---

## W tej sekcji

Każdy temat jest opisany na osobnej stronie:

| Strona | Czego dotyczy |
|---|---|
| [Konto i hasło](account.html) | Jako kto jesteś zalogowany i jak zmienić hasło konta lokalnego |
| [Preferencje](preferences.html) | Język, motyw, daty i szerokość menu |
| [Powiadomienia](notifications.html) | Powiadomienia na pulpicie o twoich zadaniach i które zadania je wywołują |
| [Uprawnienia](permissions.html) | Co pozwalają ci robić twoje role |
| [Zatwierdzenia](approvals.html) | Zatwierdzaj zadania i przekazuj swoje zatwierdzenia, gdy cię nie ma |
| [Token API](api-token.html) | Tworzenie tokenu dla skryptów i agentów AI |
