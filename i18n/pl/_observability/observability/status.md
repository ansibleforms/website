---
layout: default
title: "Stan"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Stan
{: .no_toc }

Kondycja instancji i systemów, od których zależy
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Testy

Strona **Stan**, w **Obserwowalność > Przegląd**, pokazuje użytkownikom z opcją roli `showSettings` lub `showObservability`, w jakiej kondycji jest instancja. Tylko odczytuje, więc jej odświeżenie nigdy nie wysyła poczty ani nie uruchamia zadania. Ma dwie karty, a liczba problemów jest widoczna na etykiecie karty **Testy**.

Każdy test jest zielony (w porządku), bursztynowy (wymaga uwagi) lub czerwony (problem), ze szczegółami po rozwinięciu wiersza:

| Test | Co sprawdza |
|-------|------------------|
| Połączenie z bazą danych | Baza danych odpowiada |
| Użytkownik bazy danych | Bursztynowy, gdy użytkownik ma uprawnienia do każdej bazy danych, jak `root`, zamiast tylko do `AnsibleForms.*` |
| Schemat bazy danych | Każda tabela, kolumna i indeks tej wersji istnieje, a jeśli nie, która łatka się nie powiodła; bursztynowy, gdy brakuje tylko indeksu |
| Harmonogram zadań | Worker uruchamia zadania systemowe i żadne z nich nie przestało być planowane |
| Węzły | Procesy w bazie danych, bursztynowy, gdy działają w różnych wersjach |
| Zadania | Działające zadania i zadania czekające na zatwierdzenie, bursztynowy, gdy zadanie działa dłużej niż 24 godziny |
| Narzędzia kopii zapasowych | Polecenie zrzutu z [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) istnieje, i jego wersja |
| Ostatnia kopia zapasowa | Bursztynowy, gdy nie ma żadnej lub najnowsza ma więcej niż dwa dni, czerwony, gdy nie ma użytecznego zrzutu |
| Blokada projektanta | Kto trzyma blokadę projektanta, bursztynowy, gdy jest trzymana dłużej niż 8 godzin |
| Repozytoria | Czerwony, gdy repozytorium się nie powiodło lub nie ma kopii roboczej na dysku |
| Config seed | Plik [config seed](../seed/) jest czytelny i się parsuje, a jego ostatnie przeładowanie się udało |
| Magazyny sekretów | Każdy magazyn sekretów odpowiada, bursztynowy, gdy token HashiCorp Vault wygasa w ciągu 7 dni |
| Runnery | Każdy runner odpowiada i może wykonywać zadania, bursztynowy, gdy nie ma żadnego lub nie ma domyślnego runnera AnsibleForms |
| Wyrażenia serwera | Bursztynowy, gdy [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) ma wartość `legacy` |
| Sekrety | Bursztynowy, gdy `ENCRYPTION_SECRET` to publiczna wartość domyślna lub `ACCESS_TOKEN_SECRET` nie jest ustawione |
| LDAP | Serwery każdego włączonego katalogu LDAP są osiągalne, bez logowania się do nich. Bursztynowy, gdy jeden z kilku nie odpowiada lub certyfikat TLS wygasa w ciągu 14 dni, czerwony, gdy certyfikat wygasł |
| Magazyn zadań | Rozmiar tabel zadań, bursztynowy powyżej 1 GB, gdy nie ustawiono retencji zadań |
| Foldery z prawem zapisu | Do każdego skonfigurowanego folderu można zapisywać |
| Miejsce na dysku | Dysk z kopiami zapasowymi, bursztynowy od 85% zajętości i czerwony od 95% |

Wyłączone repozytorium, magazyn sekretów lub runner nie jest sprawdzany, od wersji 7.13.0: wymieniają go szczegóły jego wiersza.

---

## Informacje

Fakty o instancji, które nie mają oceny, czyli pierwsze rzeczy, o które pyta wsparcie: wersja AnsibleForms, bazowy URL, wersja i host bazy danych, źródło konfiguracji, config seed, ustawienia retencji, metody uwierzytelniania, serwer aktywnego [kanału pocztowego](../notification-channels.html), poziom i ścieżka dziennika, czas działania, strefa czasowa, wersja Node.js i platforma.

Strona odczytuje `/api/v2/health`, co wymaga zalogowanego użytkownika z `showSettings` lub `showObservability`. W systemie monitorowania używaj zamiast tego sond i metryk ze strony [Monitorowanie](../production/monitoring.html).
