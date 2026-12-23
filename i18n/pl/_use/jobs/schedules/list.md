---
layout: default
title: "Strona harmonogramów"
parent: "Harmonogramy"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# Strona harmonogramów
{: .no_toc }

Wszystkie harmonogramy na jednej liście i strona każdego z nich
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla użytkowników z `allowScheduledJobs`: znajdowanie, zmienianie, uruchamianie i wyłączanie harmonogramów.

---

## Lista harmonogramów

**Zadania > Zaplanowane** wyświetla każdy harmonogram i wymaga `allowScheduledJobs`; wiersz otwiera własną stronę harmonogramu.

| Kolumna | Pokazuje |
|---|---|
| **Włączony** | Czy harmonogram uruchamia się sam według swojego planu |
| **Nazwa** i **Formularz** | Harmonogram i formularz, który uruchamia |
| **Harmonogram** | Jego plan zwykłym językiem, np. *At 02:00 AM*; najedź na niego, aby zobaczyć cron lub samą regułę |
| **Ostatnie uruchomienie** | Kiedy uruchomił się ostatnio |
| **Następne uruchomienie** | Kiedy uruchomi się następnym razem, kreska, gdy nie ma przed sobą żadnego uruchomienia |
| **Stan** | Jego ostatnie uruchomienie: czy uruchomił zadanie, lub **Uruchamianie…**, gdy właśnie je uruchamia |

Kolumna **Harmonogram** opisuje harmonogram jednorazowy jako **Jednorazowe uruchomienie**. Reguła rrule, której nie da się opisać zwykłym językiem, jest wyświetlana bez zmian. Menu każdego wiersza oferuje:

| Akcja | Co robi |
|---|---|
| **Edytuj** | Otwiera stronę harmonogramu |
| **Uruchom teraz** | Uruchamia harmonogram teraz, bez czekania na jego plan |
| **Włącz** lub **Wyłącz** | Włącza lub wyłącza harmonogram, zależnie od tego, co pokazuje jego kolumna **Włączony** |
| **Usuń** | Usuwa harmonogram; od razu przestaje się uruchamiać |

**Nowy harmonogram** tworzy harmonogram od zera, w trzech krokach: **Szczegóły** (jego **Nazwa**, **Opis** i **Formularz**), **Harmonogram** (jego plan i koniec) oraz **Extra vars**. **Extra vars** to YAML bez formularza, który by go wypełnił, więc sam dodaj wartości potrzebne playbookowi, jako słownik (pary klucz: wartość).

---

## Strona harmonogramu

Strona harmonogramu zawiera kroki jego okna dialogowego jako karty, z **Uruchom teraz**, **Usuń** i **Zapisz** w prawym górnym rogu.

| Karta | Co zawiera |
|---|---|
| **Szczegóły** | **Nazwa**, **Opis**, **Formularz**, potem **Ostatni start**, **Uruchomione zadanie**, **Ostatnie uruchomienie**, **Następne uruchomienie** i **Włączony** |
| **Harmonogram** | Jak jest planowany (zobacz [Planowanie harmonogramu](timing.html#timing-a-schedule)) i jak się kończy (zobacz [Koniec harmonogramu](timing.html#the-end-of-a-schedule)) |
| **Extra vars** | YAML, który otrzymuje zadanie; dla harmonogramu przechowywanego w git także pytania jego pliku |
| **Uruchomienia** | Zadania, które uruchomił, od najnowszego; wiersz otwiera zadanie |

Pole **Ostatni start** mówi, jak przebiegło jego ostatnie uruchomienie, jako stan: nieudane po najechaniu podaje przyczynę. **Uruchomione zadanie** prowadzi do zadania, które uruchomił, więc możesz je otworzyć i zobaczyć, jak się zakończyło. Karta **Uruchomienia** wyświetla zadania, które możesz widzieć, z użytkownikiem, jako który działały, ich początkiem, końcem, czasem trwania i stanem; ich liczba jest w tytule karty.

Przełącznik **Włączony** wstrzymuje harmonogram bez usuwania go i jest zapisywany przez **Zapisz**, jak każde pole strony. Wyłączony harmonogram pozostaje na liście ze swoimi ustawieniami, ale nie uruchamia się sam: cykliczny pomija swoje uruchomienia, a jednorazowy czeka po swojej chwili, aż zostanie ponownie włączony. **Uruchom teraz** nadal uruchamia go na żądanie. Nowy harmonogram jest włączony.
