---
layout: default
title: "Zasoby"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Zasoby
{: .no_toc }

Procesor, pamięć, żądania i miejsce na dysku, których używa serwer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Od wersji 7.14.0 zasoby to cztery strony, każda z bieżącym użyciem i historią z 90 dni. W wersji 7.13 były jedną stroną, tylko z ostatnimi 10 minutami. [Okres, wykres i tabela](./#the-period) działają na wszystkich tak samo.

---

## Moc obliczeniowa

Procesor serwera, mierzony co 5 sekund. Historia przechowuje go według godzin:

| Karta | Co pokazuje |
|---|---|
| **CPU teraz** | Jaką część swoich rdzeni serwer wykorzystuje teraz i jaka część przypada na sam AnsibleForms. Jej podpowiedź podaje wątek główny, obciążenie i od kiedy działa AnsibleForms |
| **Średnie CPU** | Średnia z okresu |
| **Najwyższe CPU** | Najbardziej obciążona minuta okresu |
| **Czas powyżej 90%** | Jak długo procesor był tak zajęty |

Wątek główny odpowiada na każde żądanie: gdy jest blisko 100%, AnsibleForms działa wolno, bez względu na to, ile rdzeni jest wolnych.

Na wykresie niebieska część słupka to średnia, a szara sięga do najwyższej wartości. Tabela ma wiersz dla każdej godziny lub dla każdego węzła, gdy jest ich kilka.

---

## Pamięć

Pamięć serwera, mierzona i przechowywana tak jak procesor. Systemowa pamięć podręczna plików nie liczy się jako używana:

| Karta | Co pokazuje |
|---|---|
| **Pamięć teraz** | Używana pamięć z całości. Jej podpowiedź podaje część AnsibleForms, jego stertę JavaScript i swap |
| **Średnia pamięć** | Średnia z okresu |
| **Najwyższa pamięć** | Minuta okresu z największą ilością używanej pamięci |
| **Udział AnsibleForms** | Część pamięci serwera, którą zajmuje AnsibleForms |

Sterta ma własny limit, a gdy jest pełna, AnsibleForms się zatrzymuje. Wykres i tabela są takie jak na stronie **Moc obliczeniowa**.

---

## Sieć

Żądania HTTP, które serwer odbiera i wysyła. Baza danych, LDAP i poczta przez SMTP to nie HTTP, więc się nie liczą:

| Karta | Co pokazuje |
|---|---|
| **Żądania przychodzące** | Żądania, które odbiera AnsibleForms, np. z przeglądarki lub skryptu, i ile na minutę jest ich teraz |
| **Żądania wychodzące** | Te, które wysyła AnsibleForms, np. do runnera, magazynu sekretów lub kanału powiadomień |
| **Nieudane żądania** | Przychodzące, na które serwer odpowiedział własnym błędem (500 i wyżej), oraz wychodzące odrzucone (400 i wyżej) lub bez odpowiedzi |
| **Średnia odpowiedź** | Jak długo serwer odpowiadał na żądanie przychodzące, i najwolniejsze z nich |

Tabela ma wiersz dla każdej godziny i ścieżki, a dla żądania wychodzącego hosta, z liczbą żądań, nieudanymi i średnim czasem. Identyfikatory w ścieżce są pokazywane jako `:id`, a zapytanie z adresu nigdy nie jest przechowywane. Tabela zawiera ostatnie 5000 wierszy okresu.

---

## Pamięć masowa

Dysk folderu danych, tego, w którym jest [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), i rozmiar każdego trwałego folderu:

| Karta | Co pokazuje |
|---|---|
| **Całe miejsce na dysku** | Rozmiar dysku |
| **Zajęte miejsce** | Co jest na nim zajęte, przez cokolwiek |
| **Wolne miejsce** | Co zostało |
| **Wszystkie foldery** | Ile zajmują razem trwałe foldery |

Wykres pokazuje, jak zapełniony był dysk każdego dnia, a kliknięcie dnia pokazuje karty i foldery z tego dnia. Każda karta jest porównywana z ostatnim wcześniejszym dniem pomiaru.

Tabela ma wiersz dla każdego folderu, z jego rozmiarem, udziałem w dysku, plikami i czasem ostatniej zmiany pliku. Foldery są mierzone ponownie, gdy otwierasz stronę, najwyżej co 5 minut, oraz po kliknięciu **Odśwież**.

---

## Co jest mierzone

W kontenerze z własnym limitem procesora lub pamięci użycie jest mierzone względem tego limitu, a bez limitu względem całej maszyny. Procesor, pamięć i dysk mają oznaczenie **Wysokie** od 85% i **Bardzo wysokie** od 95%.

Przy kilku węzłach kontrolera to, co dotyczy chwili obecnej, odnosi się do węzła, który odpowiada. Historia stron **Moc obliczeniowa**, **Pamięć** i **Sieć** obejmuje każdy węzeł.
