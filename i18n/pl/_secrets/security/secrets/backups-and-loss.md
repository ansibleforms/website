---
layout: default
title: "Kopie zapasowe i utracony klucz"
parent: "Klucze szyfrowania"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Kopie zapasowe i utracony klucz
{: .no_toc }

Przywróć na innym hoście albo zacznij od nowa bez starego klucza
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: kopia zapasowa zawiera zapisane sekrety w postaci zaszyfrowanej, a nigdy potrzebny do nich klucz.

---

## Czego potrzebuje kopia zapasowa

Kopia zapasowa celowo pomija `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` i `ACCESS_TOKEN_SECRET`: kto znajdzie kopię, nie odczyta zawartych w niej sekretów. Z każdą kopią zachowaj, w innym miejscu, klucz używany w chwili jej tworzenia. Zobacz [Kopie zapasowe](../../production/backups.html).

---

## Przywracanie

Co ustawić, zależy od klucza serwera, na którym przywracasz kopię:

| Serwer ma | Co zrobić |
|---|---|
| Klucz, z którym utworzono kopię zapasową | Nic więcej: przywróć ją |
| Inny klucz, na przykład nowy host lub klucz zmieniony od tego czasu | Przywróć ją, ustaw `ENCRYPTION_SECRET_PREVIOUS` na klucz kopii i uruchom ponownie: przywrócone sekrety są [ponownie szyfrowane](changing.html) kluczem serwera |

Do tego restartu nic, co używa zapisanego sekretu, nie może się zalogować.

---

## Gdy klucz przepadł

Nic nie przywróci zapisanych sekretów: ani AnsibleForms, ani kopia zapasowa. Najpierw sprawdź miejsca, w których może być kopia klucza:

- `Secret` w klastrze. Ten, który wygenerował chart Helm, przetrwa `helm uninstall`.
- Plik środowiska aplikacji i kopie zapasowe tego hosta.
- Kontener, który nadal działa, lub zatrzymany: `docker inspect <container>` pokazuje jego zmienne.

Bez klucza serwer odmawia uruchomienia, bo nie może odczytać tego, co jest zapisane. Aby kontynuować bez starych sekretów:

1. Zatrzymaj serwer i wykonaj kopię bazy danych.
2. Ustaw nowy `ENCRYPTION_SECRET` i tym razem zachowaj jego kopię.
3. Usuń z bazy danych znacznik starego klucza:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Uruchom serwer. Zapisane sekrety nadal tam są, ale nie da się ich odczytać.
5. Wpisz ponownie każdy sekret: poświadczenia, adresy webhooków i klucz API asystenta czatu, gdy nie jest on poświadczeniem.

{: .warning }
> Zrób to tylko wtedy, gdy klucz naprawdę przepadł. Jeśli znajdziesz go później, odczytasz nim już tylko kopię bazy danych z kroku 1.

Użytkownicy lokalni logują się jak dotąd. Sekrety trzymane w [config seedzie](../../seed/) wracają przy starcie, a te z [repozytorium](../../repositories/config-as-code.html) przy jego następnym pull.
