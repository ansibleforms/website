---
layout: default
title: "Klucz podpisujący"
parent: "Sesje i tokeny"
nav_order: 4
translated_from: b3697637875334d93040c8ca44a03ca398ba8cc2
---

# Klucz podpisujący
{: .no_toc }

Klucz stojący za każdym tokenem, na jednym lub kilku węzłach
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: `ACCESS_TOKEN_SECRET` podpisuje każdą sesję i każdy token API, więc kto go ma, może tworzyć własne.

---

## Ustawianie

Zanim instancja zacznie być używana, ustaw [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) na długi losowy tekst:

```bash
openssl rand -hex 32
```

Ustawia się go tylko w środowisku: strony ustawień nigdy go nie pokazują ani nie zmieniają, a kopie zapasowe go pomijają. Trzymaj jego kopię w swoim menedżerze sekretów, obok [sekretu szyfrowania](../security/secrets.html).

---

## Gdy nie jest ustawiony

AnsibleForms tworzy wtedy losowy klucz przy każdym starcie i zapisuje w dzienniku ostrzeżenie `[SECURITY]`:

- Każdy restart wylogowuje wszystkich.
- Każdy token API przestaje działać przy restarcie, także te, które nigdy nie wygasają.
- Węzeł z `AF_ROLE=controller` odmawia uruchomienia.

---

## Kilka węzłów

Każdy węzeł kontrolera potrzebuje tego samego `ACCESS_TOKEN_SECRET`, aby token wydany przez jeden był przyjmowany przez pozostałe. Lista zakończonych tokenów jest w bazie danych: wylogowanie lub unieważnienie na jednym węźle obowiązuje na wszystkich. Zobacz [Skalowanie](../production/scaling.html).

---

## Zmiana klucza

1. Ustaw nową wartość na każdym węźle aplikacji.
2. Uruchom je ponownie.
3. Użytkownicy logują się ponownie, a właściciele tokenów API tworzą nowe.

Zmiana nie dotyczy haseł i poświadczeń zapisanych w bazie danych: te chroni `ENCRYPTION_SECRET`.
