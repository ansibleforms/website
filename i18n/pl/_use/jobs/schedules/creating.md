---
layout: default
title: "Planowanie formularza"
parent: "Harmonogramy"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Planowanie formularza
{: .no_toc }

Uruchamianie formularza później lub wielokrotnie, z samego formularza
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla każdego, komu pozwala na to rola: akcje obok **Wyślij** i o co pyta każda z nich.

---

## Akcje formularza

Formularz może zrobić więcej niż natychmiastowe uruchomienie: lista rozwijana obok jego przycisku **Wyślij** zawiera trzy kolejne akcje.

| Akcja | Co robi | Opcja roli |
|---|---|---|
| **Harmonogram (cykliczny)** | Tworzy harmonogram, który uruchamia formularz według wyrażenia cron | `allowScheduledJobs` |
| **Uruchom później (jednorazowo)** | Tworzy harmonogram, który uruchamia formularz raz, w wybranym dniu i o wybranej godzinie | `allowPlannedJobs` |
| **Zapisz** | Zapisuje wartości pól, aby można je było później ponownie wczytać do formularza | `allowStoredJobs` |

Akcja, której opcja roli jest wyłączona, nie jest wyświetlana. Przed każdą z nich formularz jest walidowany, tak jak przy **Wyślij**. Obie akcje harmonogramu tworzą wpis w **Zadania > Zaplanowane**; **Zapisz** tworzy wpis na stronie **Zapisane zadania**. Pasek boczny strony [Zadania](../) otwiera je w sekcji **Przyszłe** jako **Zaplanowane** i **Zapisane**. Opcje ról opisano w [Opcje ról](../../repositories/role-options.html).

{: .warning }
> Traktuj `allowScheduledJobs` jako opcję na poziomie administratora. Jej harmonogramy nie należą do użytkownika, który je utworzył: każdy użytkownik z tą opcją widzi wszystkie harmonogramy i może je zmieniać. Taki harmonogram działa też z uprawnieniami administratora, dla dowolnego formularza, niezależnie od dostępu samego twórcy. Przyznawaj ją tylko rolom, którym zaufałbyś jak administratorom.

{: .note }
> **Uruchom później (jednorazowo)** wymaga tylko `allowPlannedJobs`. Planuje uruchomienie **jako użytkownik, który je wybiera**, także administrator: serwer sprawdza, czy użytkownik może uruchomić formularz, a zadanie działa jako on i należy do niego, gdy nadejdzie jego czas (zobacz [Zaplanowane uruchomienia](planned-runs.html)).

---

## Planowanie formularza

Wypełnij formularz, a następnie otwórz listę rozwijaną obok **Wyślij** i wybierz jedną z akcji harmonogramu.

- **Harmonogram (cykliczny)** otwiera **Utwórz harmonogram**: wpisz **Nazwa** i **Wyrażenie cron** (domyślne `0 0 * * *` uruchamia codziennie o północy), a następnie wybierz **Utwórz harmonogram**.
- **Uruchom później (jednorazowo)** otwiera **Uruchom później**: wpisz **Nazwa** i wybierz datę i godzinę **Uruchom o**, a następnie wybierz **Zaplanuj zadanie**.

Nazwa musi być unikalna wśród wszystkich harmonogramów. Harmonogram zachowuje nazwę formularza i kopię extravars, które formularz wygenerował w tym momencie, zapisaną jako YAML; każde uruchomienie używa tej kopii, więc edytuj ją na stronie harmonogramu, aby zmienić to, co otrzymuje zadanie. Aby zamiast tego zaplanować go regułą rrule lub nadać mu koniec, otwórz jego stronę i zmień jego kartę **Harmonogram**.

![Harmonogramy](../../assets/screenshots/schedules.jpg)
