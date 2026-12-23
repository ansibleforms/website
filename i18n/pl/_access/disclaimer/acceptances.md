---
layout: default
title: "Akceptacje"
parent: "Zastrzeżenie"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Akceptacje
{: .no_toc }

Kto zaakceptował którą wersję i ponowne pytanie niektórych użytkowników
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: zapis odpowiedzi każdego użytkownika, na potrzeby audytu lub ponownego pytania.

---

## Kto zaakceptował

Karta **Akceptacje** na [stronie wersji](versions.html#a-versions-page) wyświetla je, od najnowszych:

| Kolumna | Znaczenie |
|---|---|
| **Użytkownik** | Nazwa użytkownika |
| **Logowanie** | Jak się zalogował: lokalnie, LDAP, Microsoft Entra ID lub OpenID Connect |
| **Zaakceptowano** | Kiedy |
| **Adres IP** | Skąd |
| **Przeglądarka** | Jego przeglądarka |

Listę można wyeksportować, jak każdą tabelę. Za reverse proxy ustaw `TRUST_PROXY`, aby adres był adresem użytkownika, a nie proxy: zobacz [Adresy klientów](../production/reverse-proxy.html#client-addresses).

---

## Ponowne pytanie użytkowników

Od wersji 7.3.0 wybranych użytkowników można poprosić o ponowną akceptację wersji, bez pytania wszystkich:

1. Otwórz wersję i jej kartę **Akceptacje**.
2. Użyj **Poproś ponownie** w menu wiersza użytkownika albo zaznacz kilka wierszy i użyj **Poproś ponownie** nad listą.
3. Potwierdź.

Ich akceptacje zostają usunięte, a zastrzeżenie pojawia się przy ich następnej stronie lub akcji, bez ponownego logowania.

---

## W dzienniku audytu

[Dziennik audytu](../production/logs.html#audit-trail) zapisuje też każdą akceptację, każde odrzucenie i każdą zmianę zastrzeżenia. Odrzucenie widać tam, a nie na karcie **Akceptacje**.
