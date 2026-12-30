---
layout: default
title: "Jobstatussen"
parent: "Jobs"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Jobstatussen
{: .no_toc }

Elke status die een job kan hebben, en wat je met een job in die status kunt doen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De statussen
{: #job-statuses }

AnsibleForms zet de volgende statussen op een job. De lijst toont elke status als een gekleurd label:

| Status | Betekenis | Wat je kunt doen |
|---|---|---|
| `running` | De job draait, of een goedgekeurde of gepauzeerde job is hervat | De uitvoer volgen, hem afbreken, een playbook of workflow pauzeren |
| `approve` | De job wacht bij een [goedkeuringspunt](../forms/approval.html) voordat hij draait, voor een stap van een multistep, of bij een goedkeuringsknooppunt van een workflow | Keur hem goed of wijs hem af, als je een van zijn goedkeurders bent; breek vanaf 7.14.0 een workflow bij een goedkeuringsknooppunt af, als je de job mag afbreken |
| `paused` | De job wacht tussen twee stappen: iemand heeft hem [gepauzeerd](pausing.html), of zijn runner herstartte onder een playbook | Hem hervatten, hem afbreken. Blijft hij langer dan [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (standaard 24 uur) gepauzeerd, dan wordt hij afgebroken |
| `success` | Het playbook, de sjabloon of elke stap is zonder fouten afgerond | De uitvoer bekijken, herstarten, verwijderen |
| `failed` | De job is met een fout geëindigd, of het starten zelf is mislukt | De uitvoer bekijken om te zien waarom, herstarten, verwijderen |
| `warning` | Het playbook is afgerond maar [vraagt aandacht](#a-job-that-needs-attention): iemand moet het opvolgen. Of een multistep is afgerond, maar een stap met `continue` is mislukt | Op de jobpagina lezen waarom, het opvolgen, herstarten, verwijderen |
| `aborted` | De job is vanuit AnsibleForms afgebroken, hij bleef te lang gepauzeerd, of hij is geannuleerd op de runner waarop hij draaide, zoals AWX | De uitvoer bekijken, herstarten, verwijderen |
| `rejected` | Een goedkeurder wees de job af, of vanaf 7.12.0 verliep de tijd van zijn goedkeuring; wat op de goedkeuring wachtte, is nooit uitgevoerd | De uitvoer bekijken, herstarten, verwijderen |
| `abandoned` | AnsibleForms is gestopt met het volgen van de job (zie [Verlaten jobs](cleanup.html#abandoned-jobs)) | De beheerde hosts controleren, herstarten, verwijderen |

`running` is blauw, `success` groen met de tekst **Geslaagd**, en `failed` rood. `approve` heeft de tekst **Wacht op goedkeuring** en is net als `paused` oranje, zodat een job die op een persoon wacht zich onderscheidt van de gestopte jobs; `warning` heeft de tekst **Vraagt aandacht**, en het is net als `aborted` en `rejected` amber. `abandoned` is grijs: niemand heeft hem gestopt, wat hem uitvoerde is weg.

---

## Een job die aandacht vraagt

Vanaf 7.8.0 kan een playbook dat zoals bedoeld is afgerond, maar werk overlaat voor een operator (een goedkeuring elders, een handmatige stap, een gedeeltelijke toepassing), zijn job laten eindigen als **Vraagt aandacht** (`warning`) met een bericht, in plaats van een `failed` die op kapotte automatisering lijkt of een `success` die verbergt wat er nog te doen is. Het playbook geeft dat op een van twee manieren aan:

* een **statusbestand** naast het playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (of `.yaml`), op een AnsibleForms-runner, die het leest zodra het playbook eindigt en het daarna verwijdert
* **`set_stats`** met de sleutel `af_job_status`, op een AnsibleForms-runner en op AWX, AAP of Ascender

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

AnsibleForms geeft het job-id mee in de extravars (`__ansibleforms__.job.id`), zodat het playbook het pad van het bestand kan opbouwen. Het bestand wint als een playbook beide doet.

* Alleen een playbook dat **geslaagd** is kan eindigen als Vraagt aandacht: een mislukte job blijft `failed` en een afgebroken job `aborted`, wat het bestand ook zegt
* Een ongeldig bestand (geen bericht, een andere status, kapotte YAML) wordt genegeerd: de job blijft geslaagd, en de uitvoer zegt waarom in een `[WARNING]`-regel
* Het bericht verschijnt op de jobpagina in een amberkleurig vak, met het detail eronder ingeklapt als YAML, als tooltip van de status in de lijst, en in de laatste uitvoerregel van de job. **Vraagt aandacht** onder **Verleden** in het jobsmenu toont deze jobs
* [Meldingen](../notifications/jobs.html) met `onStatus: [warning]` worden voor deze jobs verstuurd; de mail en de kanalen bevatten het bericht, een webhook als [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* In een multistep slaagt een stap die aandacht vraagt en draait de volgende stap; de multistep vraagt dan ook aandacht. In een [workflow](../workflows/) telt de job als geslaagd voor het volgende knooppunt

Jobs van Semaphore, Rundeck en Jenkins kunnen niet eindigen als Vraagt aandacht.
