---
layout: default
title: "Jobs pauzeren"
parent: "Jobs"
nav_order: 5
translated_from: b01295f653c2e2814b1e8322233606b6a4ec52c3
---

# Jobs pauzeren
{: .no_toc }

Een lopende job tussen twee stappen stilzetten, en hem later verder laten gaan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vanaf 7.10.0 kan een playbook- of workflowjob gepauzeerd en hervat worden, en overleeft een playbook een herstart van zijn runner.

---

## Wat een pauze doet

Een pauze stopt een job nooit halverwege: wat nu draait, maakt het af, en de job wacht vóór zijn volgende stap.

| Job | Pauzeert | Tijdens de pauze |
|---|---|---|
| Een playbook op een AnsibleForms-runner | Vóór zijn volgende taak | Zijn proces wacht, levend, en houdt een plek van zijn runner bezet |
| Een workflow | Zodra zijn lopende knooppunten klaar zijn, vóór het volgende | Er draait niets; elke controller-node kan hem hervatten |

Een workflow pauzeert als geheel: een knooppunt met een playbook maakt het af, en geen knooppunt pauzeert alleen.

Andere jobs kunnen niet pauzeren en bieden alleen **Afbreken**:

* de jobs van AWX, AAP en Ascender, en die van Semaphore, Rundeck en Jenkins;
* een multistep-job (verouderd).

De uitvoer meldt `Paused by` en `Resumed by` met de gebruiker, en de duur laat de tijd weg dat de job gepauzeerd was.

---

## Wie een job mag pauzeren

Pauzeren en hervatten hebben geen eigen rolinstelling; ze zijn voor wie iets met de job mag doen:

| Gebruiker | Mag pauzeren en hervatten |
|---|---|
| De eigenaar van de job | Zijn eigen jobs |
| Admin (rol `admin`), of rolinstelling `manageAllJobs` | Elke job |

`showAllJobLogs` toont de jobs van andere gebruikers, maar laat je ze niet pauzeren. De `abortable: false` van een formulier, waarmee vanaf 7.14.0 alleen een admin [zijn jobs kan afbreken](actions.html#abort-a-job), houdt het pauzeren of hervatten ervan niet tegen.

---

## Pauzeren en hervatten

Een job die kan pauzeren, toont een oranje knop op zijn pagina, tussen **Actief** en **Afbreken**, en op zijn formulier zolang hij draait:

* **Pauzeren na de huidige taak**, voor een playbook;
* **Pauzeren na de huidige stap**, voor een workflow.

Eenmaal gevraagd, zegt de knop **Pauze aangevraagd** tot de job zijn pauze bereikt. Hij heeft dan status `paused`, zijn tijd staat stil, en zijn pagina opent aan het einde van de uitvoer, met **Hervatten** in oranje en zijn eindvak met de naam **Pauzetijd**.

De titelregel van de pagina van de job biedt ook **Job pauzeren** en **Job hervatten**. Via de API zijn dat `POST /api/v2/job/{id}/pause` en `POST /api/v2/job/{id}/resume`; een hervatting vóór de pauze bereikt is, trekt hem in.

---

## De lijst Gepauzeerd

Het menu **Jobs** toont ze onder **Heden**, als **Gepauzeerd** (`/jobs/paused`), het aantal oranje zolang er een wacht. Aangevinkte jobs worden samen hervat met **Hervatten**, of samen afgebroken met **Afbreken**, dat eerst vraagt. Het menu van de rij (⋮) van een gepauzeerde job biedt ook **Hervatten** en **Afbreken**, en een klik op de rij opent zijn pagina, op de plaats waar hij stopte.

---

## De tijdslimiet van een pauze

Een job die te lang gepauzeerd blijft, wordt afgebroken: een gepauzeerd playbook houdt een plek van zijn runner, zijn geheugen en zijn verbindingen bezet.

| Instelling | Standaard | Wat ze instelt |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | De uren dat een job gepauzeerd mag blijven; `0` breekt er nooit een af |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Wanneer de controle draait |

De [systeemtaak](system-tasks.html) **Verlopen gepauzeerde jobs afbreken** controleert elke 5 minuten de gepauzeerde jobs en breekt de jobs af die langer dan de limiet gepauzeerd zijn, wat hun uitvoer meldt. De limiet staat onder **Instellingen > Systeem > Jobs**, op het tabblad **Limieten** (**Algemeen**, op het tabblad **Jobs**, tot en met 7.13).

---

## Hervatten na een herstart van de runner

Een playbook houdt tijdens het draaien checkpoints bij, zodat een herstart van zijn runner het niet als verlaten beëindigt. Na elke taak legt de runner de facts van elke host vast, de geregistreerde resultaten, de waarden van `set_fact` en `include_vars` en de eerste onafgemaakte taak, versleuteld opgeslagen in de database, nooit getoond, en verwijderd als de job eindigt.

Kwam zijn runner terug zonder het playbook, dan wordt het gepauzeerd in plaats van verlaten, en de uitvoer zegt waar het stopte. **Hervatten** start het bij de eerste onafgemaakte taak, met zijn facts en variabelen, zonder zijn mislukte hosts.

Een playbook hervat goed als:

* elke taak een `name` zonder Jinja heeft, die geen andere taak van het playbook gebruikt;
* het `import_tasks` en `import_role` gebruikt, geen `include_tasks`, `include_role`, `add_host`, `group_by` of `run_once`;
* zijn taken idempotent zijn: de taak die liep toen de runner stopte, draait opnieuw, op elke host;
* zijn plays draaien met de strategie `linear`, zonder `serial` of `vars_prompt`.

Een hervatting wordt geweigerd waar niets te herstellen is, zoals in een blok met `rescue` of `always`, of zolang een gemelde handler niet gedraaid heeft. De pagina van de job verbergt dan **Hervatten**, de uitvoer zegt waarom, en alleen **Afbreken** blijft over.

---

## Welke runners kunnen pauzeren

Een playbook pauzeren vraagt een runner vanaf 7.10.0, en zijn checkpoints een runner in een socketmodus:

| Runner | Pauzeren en hervatten | Hervatten na een herstart |
|---|---|---|
| [Node-runner](../rte/run.html), modus `outbound` of `inbound` | Ja | Ja |
| Node-runner, verouderde modus `database` | Ja | Nee: de job eindigt als verlaten |
| [AnsibleForms-runner](../rte/runner/#pause-and-resume) | Ja, op Docker, Podman en Kubernetes | Ja |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Nee | Nee |

Op Kubernetes kan een job die de runner vóór zijn upgrade naar 7.10.0 startte, niet pauzeren: hij logt de pauze en de job draait door. Een playbook dat vóór 7.10.0 startte, hield geen checkpoints bij en kan na een herstart niet hervatten.
