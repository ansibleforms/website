---
layout: default
title: "Klucze szyfrowania"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Klucze szyfrowania
{: .no_toc }

Dwa główne sekrety, co chronią i jak je zmienić
{: .fs-6 .fw-300 }

---

Dla administratorów: klucze, których potrzebuje sam AnsibleForms. Sekrety, którymi loguje się do innych systemów, to [poświadczenia](../credentials.html), a jak sekret do nich trafia, opisuje strona [Sekrety ze środowiska](../secrets-from-the-environment.html).

---

## Dwa główne sekrety

Wszystko inne chronią dwa sekrety, a każdy ma własne zadanie:

| Sekret | Co chroni | Jeśli nie jest ustawiony | Gdy się zmieni |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Hasła i tokeny zapisane w bazie danych | Używany jest domyślny klucz, publicznie dostępny w kodzie źródłowym | Zapisane sekrety są [ponownie szyfrowane](secrets/changing.html), gdy podasz też stary klucz |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Sesje i tokeny API | Przy każdym starcie tworzony jest losowy klucz, więc każdy restart wylogowuje wszystkich | Kończą się wszystkie sesje i tokeny API |

Ustaw oba, zanim instancja będzie zawierać prawdziwe dane:

1. Utwórz dwie różne losowe wartości, po jednej dla każdego.
2. Umieść je w środowisku serwera, nigdy w pliku, który commitujesz.
3. Zachowaj kopię obu w swoim menedżerze sekretów: AnsibleForms nigdy ich nie pokazuje i pomija je w swoich kopiach zapasowych.

Dopóki któregoś brakuje, każdy start zapisuje w dzienniku ostrzeżenie `[SECURITY]`, a kontrola **Sekrety** w [Monitorowaniu](../production/monitoring.html) jest bursztynowa.

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Sekret szyfrowania](secrets/encryption-secret.html) | Co szyfruje, jak utworzyć dobry i które serwery go potrzebują |
| [Zmiana klucza](secrets/changing.html) | Ustaw go po raz pierwszy lub zastąp, nie tracąc zapisanych sekretów |
| [Kopie zapasowe i utracony klucz](secrets/backups-and-loss.html) | Przywróć na innym hoście albo zacznij od nowa bez starego klucza |
| [Rozwiązywanie problemów](secrets/troubleshooting.html) | Komunikaty przy starcie i co zrobić |
| [Klucz podpisujący](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, w sekcji Sesje i tokeny |
