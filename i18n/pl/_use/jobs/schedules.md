---
layout: default
title: "Harmonogramy"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Harmonogramy
{: .no_toc }

Uruchamianie formularza później, według crona lub reguły rrule, i zarządzanie wszystkimi harmonogramami
{: .fs-6 .fw-300 }

---

Dla każdego, kto chce, by formularz działał bez jego obecności: czym jest harmonogram i kto może go utworzyć.

---

## Czym jest harmonogram

Harmonogram sam uruchamia formularz, z wartościami, z którymi go utworzono: raz o ustalonej porze albo wielokrotnie. Każde uruchomienie to zwykłe [zadanie](./), z własnym stanem i wynikiem.

Tworzysz go z formularza, strzałką obok **Wyślij**, albo w **Zadania > Zaplanowane**. Co możesz zrobić, zależy od twoich [opcji ról](../repositories/role-options.html):

| Opcja roli | Na co pozwala |
|---|---|
| `allowPlannedJobs` | **Uruchom później**: zaplanowanie dla siebie jednego uruchomienia formularza |
| `allowScheduledJobs` | Tworzenie, wyświetlanie i zmienianie każdego harmonogramu, jednorazowego i cyklicznego: opcja na poziomie administratora (zobacz [ostrzeżenie](schedules/creating.html#the-form-actions)) |

---

## W tej sekcji

Każdy temat ma własną stronę:

| Strona | Czego dotyczy |
|---|---|
| [Planowanie formularza](schedules/creating.html) | Uruchamianie formularza później lub wielokrotnie, z samego formularza |
| [Strona harmonogramów](schedules/list.html) | Wszystkie harmonogramy na jednej liście i strona każdego z nich |
| [Terminy i zakończenie](schedules/timing.html) | Według cron, według reguły powtarzania lub raz, i kiedy się kończy |
| [Jak działa harmonogram](schedules/running.html) | Kolejka, użytkownik, jako który działa uruchomienie, i zadanie, które powstaje |
| [Zaplanowane uruchomienia](schedules/planned-runs.html) | Co robi Uruchom później: jedno uruchomienie formularza, jako użytkownik, który je zaplanował |
| [W git i API](schedules/as-code.html) | Harmonogramy przechowywane w repozytorium git i ich pola w API |
