---
layout: default
title: "Strona zapisanych zadań"
parent: "Zapisane zadania"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# Strona zapisanych zadań
{: .no_toc }

Znajdowanie, zmienianie, otwieranie i usuwanie zapisanych zadań
{: .fs-6 .fw-300 }

---

Dla każdego, czyja rola ma `allowStoredJobs`: lista i co oferuje każdy wiersz.

**Zadania > Zapisane** wymienia twoje zapisane zadania z ich formularzem, użytkownikiem, widocznością (**Prywatne** lub **Udostępnione**) oraz datami utworzenia i wygaśnięcia. Użytkownik z `showSettings` widzi zadania wszystkich. Tego, co udostępnili ci inni, tu nie ma: znajdziesz to w **Wczytaj z zapisanych** na danym formularzu.

Od wersji 7.6.0 samo `allowStoredJobs` otwiera **Zadania > Zapisane** i jego przycisk **Nowe zapisane zadanie**, co wcześniej wymagało także `showSettings` lub `allowScheduledJobs`. Jego lista **Formularz** oferuje formularze, które otwierają twoje role; użytkownicy z `showSettings` lub `allowScheduledJobs` dostają każdy formularz.

Od wersji 7.7.0 lista ma sortowalną kolumnę **Ostatnio użyte**, która odróżnia używane zapisane zadania od porzuconych.

- **Edytuj** otwiera własną stronę zapisanego zadania: jego **Szczegóły** (nazwa, opis, formularz, użytkownik, czy jest udostępnione, kiedy zostało utworzone i ostatnio użyte oraz kiedy zostanie usunięte), **Wartości**, czyli zapisane wartości pól jako YAML, które można tam zmienić i zapisać, oraz **Uruchomienia**.
- **Otwórz w formularzu** otwiera jego formularz z wypełnionymi zapisanymi wartościami; nic się nie uruchamia, dopóki nie wyślesz formularza.
- **Usuń** je usuwa. Możesz zmieniać i usuwać własne zapisane zadania; użytkownicy z `showSettings` mogą to robić z dowolnymi.
