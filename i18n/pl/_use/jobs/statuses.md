---
layout: default
title: "Stany zadań"
parent: "Zadania"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Stany zadań
{: .no_toc }

Każdy stan, jaki może mieć zadanie, i co można z nim wtedy zrobić
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Stany
{: #job-statuses }

AnsibleForms ustawia na zadaniu następujące stany. Lista pokazuje każdy stan jako kolorową etykietę:

| Stan | Znaczenie | Co możesz zrobić |
|---|---|---|
| `running` | Zadanie działa lub zatwierdzone albo wstrzymane zadanie zostało wznowione | Śledzić jego wynik, przerwać je, wstrzymać playbook lub workflow |
| `approve` | Zadanie czeka w [punkcie zatwierdzenia](../forms/approval.html), zanim się uruchomi, przed krokiem formularza wieloetapowego lub w węźle zatwierdzenia workflow | Zatwierdź je lub odrzuć, jeśli jesteś jednym z zatwierdzających; od 7.14.0 przerwij workflow w węźle zatwierdzenia, jeśli możesz przerwać zadanie |
| `paused` | Zadanie czeka między dwoma krokami: ktoś je [wstrzymał](pausing.html) albo jego runner zrestartował się w trakcie playbooka | Wznowić je, przerwać je. Wstrzymane dłużej niż [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (domyślnie 24 godziny) jest przerywane |
| `success` | Playbook, szablon lub każdy krok zakończył się bez błędów | Wyświetlić wynik, uruchomić ponownie, usunąć |
| `failed` | Zadanie zakończyło się błędem lub samo uruchomienie się nie powiodło | Wyświetlić wynik, aby sprawdzić przyczynę, uruchomić ponownie, usunąć |
| `warning` | Playbook się zakończył, ale [wymaga uwagi](#a-job-that-needs-attention): ktoś musi się nim zająć. Albo formularz wieloetapowy się zakończył, ale krok z ustawionym `continue` zakończył się błędem | Przeczytać przyczynę na stronie zadania, zająć się nim, uruchomić ponownie, usunąć |
| `aborted` | Zadanie przerwano z AnsibleForms, zbyt długo pozostawało wstrzymane albo anulowano je na runnerze, na którym działało, na przykład AWX | Wyświetlić wynik, uruchomić ponownie, usunąć |
| `rejected` | Zatwierdzający odrzucił zadanie albo, od wersji 7.12.0, upłynął limit czasu jego zatwierdzenia; to, co czekało na zatwierdzenie, nigdy się nie uruchomiło | Wyświetlić wynik, uruchomić ponownie, usunąć |
| `abandoned` | AnsibleForms przestał śledzić zadanie (zobacz [Porzucone zadania](cleanup.html#abandoned-jobs)) | Sprawdzić zarządzane hosty, uruchomić ponownie, usunąć |

`running` jest niebieski, `success` zielony i brzmi **Zakończone powodzeniem**, a `failed` czerwony. `approve` brzmi **Oczekuje na zatwierdzenie** i tak jak `paused` jest pomarańczowy, więc zadanie czekające na człowieka odróżnia się od zatrzymanych; `warning` brzmi **Wymaga uwagi** i, podobnie jak `aborted` i `rejected`, jest bursztynowy. `abandoned` jest szary: nikt go nie zatrzymał, ale to, co je uruchamiało, zniknęło.

---

## Zadanie wymagające uwagi

Od wersji 7.8.0 playbook, który zakończył się zgodnie z założeniem, ale zostawia pracę operatorowi (zatwierdzenie gdzie indziej, krok ręczny, częściowe zastosowanie zmian), może zakończyć swoje zadanie jako **Wymaga uwagi** (`warning`) z komunikatem, zamiast jako `failed`, które wygląda na zepsutą automatyzację, lub `success`, które ukrywa to, co zostało do zrobienia. Playbook sygnalizuje to na jeden z dwóch sposobów:

* **plik stanu** obok playbooka, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (lub `.yaml`), na runnerze AnsibleForms, który odczytuje go, gdy playbook się zakończy, a następnie go usuwa
* **`set_stats`** z kluczem `af_job_status`, na runnerze AnsibleForms oraz na AWX, AAP lub Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms przekazuje id zadania w extravars (`__ansibleforms__.job.id`), więc playbook może zbudować ścieżkę pliku. Gdy playbook robi jedno i drugie, wygrywa plik.

* Tylko playbook, który **zakończył się powodzeniem**, może zakończyć się jako Wymaga uwagi: nieudane zadanie pozostaje `failed`, a przerwane `aborted`, niezależnie od zawartości pliku
* Nieprawidłowy plik (brak komunikatu, inny stan, uszkodzony YAML) jest ignorowany: zadanie pozostaje zakończone powodzeniem, a jego wynik podaje przyczynę w wierszu `[WARNING]`
* Komunikat jest wyświetlany na stronie zadania w bursztynowym polu, ze szczegółami zwiniętymi pod nim jako YAML, jako podpowiedź stanu na liście oraz w ostatnim wierszu wyniku zadania. **Wymaga uwagi** w sekcji **Przeszłe** w menu zadań wyświetla te zadania
* [Powiadomienia](../notifications/jobs.html) z `onStatus: [warning]` są dla nich wysyłane; poczta i kanały zawierają komunikat, webhook jako [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* W formularzu wieloetapowym krok, który wymaga uwagi, zostaje zaliczony i uruchamia się następny krok; cały formularz wieloetapowy również wymaga wtedy uwagi. W [workflow](../workflows/) zadanie liczy się jako zakończone powodzeniem dla następnego węzła

Zadania Semaphore, Rundeck i Jenkins nie mogą zakończyć się jako Wymaga uwagi.
