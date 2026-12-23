---
layout: default
title: "Jak działa harmonogram"
parent: "Harmonogramy"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Jak działa harmonogram
{: .no_toc }

Kolejka, użytkownik, jako który działa uruchomienie, i zadanie, które powstaje
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów i autorów playbooków: co się dzieje, gdy nadchodzi termin harmonogramu.

---

## Gdy nadchodzi termin
{: #how-a-schedule-runs }

Gdy nadchodzi termin harmonogramu, trafia on do kolejki, a serwer uruchamia harmonogramy z kolejki po jednym, sprawdzając kolejkę co 10 sekund.

- **Cykliczne** harmonogramy pomijają uruchomienie, gdy poprzednie wciąż jest w kolejce lub jest właśnie uruchamiane. Na samo zadanie nie czekają: zadanie, które trwa dłużej niż odstęp między dwoma uruchomieniami, nakłada się na następne.
- Harmonogramy **jednorazowe** uruchamiają się w ciągu minuty od swojej chwili, a następnie są usuwane (lub zachowywane jako wyłączone, gdy **Usuń po uruchomieniu** jest wyłączone), także gdy zostały uruchomione przez **Uruchom teraz**.
- **Stan** ma wartość `success`, gdy zadanie zostało uruchomione, i `failed`, gdy nie dało się go uruchomić. `success` mówi tylko, że zadanie zostało uruchomione: otwórz zadanie, aby zobaczyć, jak się zakończyło.

Harmonogram utworzony z `allowScheduledJobs` działa jako wbudowany użytkownik `Schedule Service` (typ `schedule`) z rolą `admin`. Może uruchomić dowolny formularz, niezależnie od dostępu osoby, która utworzyła harmonogram, a `ansibleforms_user` w jego extravars opisuje tego użytkownika. [Zaplanowane uruchomienie](planned-runs.html) działa natomiast jako użytkownik, który je zaplanował.

Zadanie otrzymuje też obiekt `schedule`, dzięki czemu playbook wie, że uruchomił go harmonogram:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Jego `one_time_run` to chwila uruchomienia harmonogramu jednorazowego, `null` dla cyklicznego. Zawiera też pozostałe ustawienia harmonogramu, takie jak `enabled` i `repository`, oraz `run_at`: tę samą chwilę pod nazwą sprzed wersji 7.8.0 (przestarzałe, usunięte w wersji 8).

---

## Gdy formularz się zmienia

Harmonogram odwołuje się do formularza po nazwie i uruchamia go w postaci zdefiniowanej w chwili każdego uruchomienia.

- **Formularz zostaje zmieniony**: następne uruchomienie używa nowej definicji (playbook, szablon, inwentarz) z extravars zapisanymi w harmonogramie. Formularz nie jest renderowany, więc żadne pole nie jest przeliczane; dostosuj extra vars harmonogramu.
- **Formularz zostaje przemianowany lub usunięty**: uruchomienie kończy się błędem, **Stan** zmienia się na `failed`, a **Ostatni start** po najechaniu pokazuje `Failed to launch: No such form '<name>'`. Edytuj harmonogram i wybierz właściwy formularz albo go usuń.

---

## Zaplanowane zadania w historii zadań

Każde uruchomienie harmonogramu tworzy zwykłe zadanie, widoczne na stronie [Zadania](../) z `Schedule Service` jako użytkownikiem albo, dla zaplanowanego uruchomienia, z użytkownikiem, który je zaplanował. Zadanie `Schedule Service` nie należy do osoby, która utworzyła harmonogram, więc widzą je tylko administratorzy i użytkownicy z `showAllJobLogs`; zadanie zaplanowanego uruchomienia widzi także jego użytkownik. Karta **Uruchomienia** harmonogramu wymienia zadania, które uruchomił, a jego **Uruchomione zadanie** prowadzi do ostatniego.
