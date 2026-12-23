---
layout: default
title: "Rozwiązywanie problemów"
parent: "Klucze szyfrowania"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Rozwiązywanie problemów
{: .no_toc }

Komunikaty przy starcie i co zrobić
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: komunikaty o kluczu są w dzienniku serwera, a gdy `AF_ROLE` dzieli serwer, w dzienniku workera. Większość zaczyna się od `[SECURITY]`.

---

## Komunikaty

Każdy z nich mówi, czy coś zostało zmienione:

| Komunikat | Co zrobić |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Tylko ostrzeżenie. [Ustaw klucz](encryption-secret.html#setting-it): zapisane sekrety zostaną nim ponownie zaszyfrowane |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | Serwer się nie uruchamia i nic nie zostało zmienione. Ustaw `ENCRYPTION_SECRET_PREVIOUS` na stary klucz albo przywróć stary klucz |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | Dalsza część komunikatu mówi dlaczego. Sekrety nadal mają stary klucz |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nic: udało się |

---

## Klucza nie zmieniono, a serwer odmawia uruchomienia

Wartość, która dociera do serwera, nie jest wtedy tą, o której myślisz:

| Co sprawdzić | Dlaczego |
|---|---|
| Cudzysłów wokół wartości | `docker run --env-file` czyni go częścią klucza |
| `$` w wartości | Docker Compose go zastępuje: ujmij wartość w pojedynczy cudzysłów |
| Znak końca wiersza na końcu | `Secret` utworzony przez `echo` go zawiera: użyj `printf '%s'` |
| Inny plik lub `Secret` | Nowy kontener odczytuje inny niż poprzedni |

Więcej na ten temat na stronie [Sekrety ze środowiska](../../secrets-from-the-environment/troubleshooting.html).

---

## Żadne logowanie do innego systemu się nie udaje

LDAP, runnery i repozytoria naraz odrzucają swoje hasło, gdy węzeł odczytuje sekrety innym kluczem:

- **Tylko na jednym węźle**: nie ma on tego samego `ENCRYPTION_SECRET` co pozostałe.
- **Po przywróceniu**: kopię zapasową utworzono z innym kluczem, zobacz [Przywracanie](backups-and-loss.html#restoring-it).
- **`Invalid key length` w dzienniku**: klucz zawiera literę diakrytyczną, zobacz [Jak utworzyć dobry sekret](encryption-secret.html#making-a-good-one).
