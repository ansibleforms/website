---
layout: default
title: "Zmiana klucza"
parent: "Klucze szyfrowania"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Zmiana klucza
{: .no_toc }

Ustaw go po raz pierwszy lub zastąp, nie tracąc zapisanych sekretów
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od wersji 7.3.0 nowy `ENCRYPTION_SECRET` ponownie szyfruje każdy zapisany sekret przy następnym starcie. W starszych wydaniach każdy sekret trzeba wpisać na nowo.

---

## Jak to działa

Worker robi to przy swoim starcie, zanim cokolwiek innego zapisze sekret:

1. Ustala, którym kluczem zaszyfrowano zapisane sekrety: nowym, poprzednim czy publicznym domyślnym.
2. Odszyfrowuje każdy sekret tym kluczem i szyfruje go nowym.
3. Zapisuje wszystkie naraz: jeśli cokolwiek się nie powiedzie, nic nie zostaje zmienione, a serwer się nie uruchamia.

Instancja bez `AF_ROLE` jest swoim własnym workerem, więc wystarczy jej restart.

---

## Co ustawić

Zależy to od dotychczas używanego klucza:

| Dotychczas | Co ustawić |
|---|---|
| Brak `ENCRYPTION_SECRET`, czyli publiczny klucz domyślny | Tylko `ENCRYPTION_SECRET`, na nowy klucz |
| Własny klucz | `ENCRYPTION_SECRET` na nowy klucz i [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) na stary, na jeden start |

---

## Krok po kroku

Dla jednego serwera, gdy masz stary klucz:

1. Wykonaj [kopię zapasową](../../production/backups.html) i zachowaj stary klucz w swoim menedżerze sekretów: tylko nim da się odczytać tę kopię.
2. Pozwól zakończyć się wstrzymanym playbookom. To, co zapisały, nie jest ponownie szyfrowane, więc po restarcie z nowym kluczem nie mogą działać dalej.
3. Ustaw zmienne jak wyżej, na przykład:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Uruchom ponownie serwer i poszukaj w jego dzienniku tego wiersza:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Usuń `ENCRYPTION_SECRET_PREVIOUS` i uruchom ponownie jeszcze raz.
6. Zachowaj nowy klucz w swoim menedżerze sekretów.

---

## Przy kilku węzłach

Węzeł kontrolera ze starym kluczem nie może odczytać sekretu zaszyfrowanego nowym, a zapisując poświadczenie, zapisałby je starym kluczem. Zmień więc wszystkie razem:

1. Zatrzymaj węzły kontrolera i worker.
2. Ustaw nowy `ENCRYPTION_SECRET` na wszystkich, a `ENCRYPTION_SECRET_PREVIOUS` na workerze.
3. Uruchom worker i poczekaj na wiersz w jego dzienniku.
4. Uruchom węzły kontrolera.
5. Przekaż nowy klucz każdemu [runnerowi Node](../../rte/run.html) w trybie bazy danych, który sam się rejestruje. Runner w trybie gniazda niczego nie potrzebuje.

---

## Jeśli klucz wyciekł

Nowy klucz chroni to, co jest zapisywane od teraz, a nie to, co już skopiowano. Gdy ktoś mógł mieć zarówno stary klucz, jak i bazę danych lub kopię zapasową, zmień też same hasła i tokeny, w systemach, do których należą.
