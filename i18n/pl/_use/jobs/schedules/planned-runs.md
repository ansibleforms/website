---
layout: default
title: "Zaplanowane uruchomienia"
parent: "Harmonogramy"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Zaplanowane uruchomienia
{: .no_toc }

Co robi Uruchom później: jedno uruchomienie formularza, jako użytkownik, który je zaplanował
{: .fs-6 .fw-300 }

---

Dla administratorów: uruchomienia, które użytkownicy planują dla siebie, i jak są sprawdzane.

**Uruchom później (jednorazowo)** tworzy zaplanowane uruchomienie: jednorazowy harmonogram powiązany z użytkownikiem, który je wybrał. Od wersji 7.2.0 dotyczy to każdego użytkownika, także administratora i użytkownika z `allowScheduledJobs`.

- **Przy planowaniu** serwer sprawdza, czy użytkownik może uruchomić formularz (jego `roles`), a tryb verbose wymaga `allowVerboseMode`. Zaplanowane uruchomienie jest zawsze jednorazowe; wyrażenie cron lub reguła rrule jest odrzucane. Od wersji 7.13.0 [tryb check](../actions.html#check-mode) wymaga `allowCheckMode`.
- **Przy weryfikacji uruchomienia `enforce`** wartości pól są sprawdzane podczas planowania, więc uruchomienie, które zostałoby odrzucone, jest odrzucane, gdy użytkownik wciąż na nie patrzy.
- **Gdy się uruchamia**, zadanie działa jako ten użytkownik i należy do niego, przechodząc te same sprawdzenia co uruchomienie z przeglądarki: role formularza w ich ówczesnej postaci, usunięcie zastrzeżonych extravars i weryfikacja uruchomienia. `ansibleforms_user` opisuje tego użytkownika.

Planujący bez `allowScheduledJobs` nie widzi **Zadania > Zaplanowane**; zadanie pojawia się w jego własnej historii zadań. Zaplanowane uruchomienie jest zawsze usuwane po uruchomieniu.
