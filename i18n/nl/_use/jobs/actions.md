---
layout: default
title: "Jobacties"
parent: "Jobs"
nav_order: 4
translated_from: 9acb0180b32f743a682431307259023dc8686b28
---

# Jobacties
{: .no_toc }

Een job starten, afbreken, herstarten, goedkeuren of afwijzen, en verwijderen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Een job starten

Elke job begint bij een formulier. Open het vanaf de pagina **Formulieren**, vul de velden in en druk op **Verzenden** (stap voor stap op [Een formulier starten](../launching-a-form.html)):

1. Het formulier wordt in de browser gevalideerd, en de veldwaarden worden naar de server gestuurd.
2. De server maakt de job aan en geeft zijn nummer terug; de [`onSubmit`](../forms/job-status-action.html)-acties van het formulier worden uitgevoerd.
3. De uitvoer van de job verschijnt onder het formulier en wordt elke twee seconden vernieuwd tot de job eindigt.

De job verschijnt ook op de pagina **Jobs**, waar je hem later kunt volgen.

### Wie een formulier kan starten

Een formulier wordt getoond, en kan worden gestart, voor gebruikers die een van de [rollen](../repositories/roles.html) uit zijn lijst `roles` hebben. De rol `default`, die elke gebruiker heeft, maakt een formulier beschikbaar voor iedereen die kan aanmelden.

### Voordat je verzendt

De balk boven de velden biedt een paar hulpmiddelen, elk alleen zichtbaar als je rol het toestaat:

| Knop | Wat het doet | Rolinstelling |
|---|---|---|
| **Geschiedenis** | Toont hoe lang het formulier meestal duurt, hoe vaak het slaagt en de laatste uitvoeringen, vanaf 7.14.0 (zie [Geschiedenis van het formulier](#form-history)) | geen |
| **Extravars** | Toont vooraf de extravars die de job krijgt, terwijl je de velden invult | `showExtravars` |
| **verbose** | Voert de job uit in verbose-modus | `allowVerboseMode` |
| **check mode** | Voert de job uit als proefrun, vanaf 7.13.0 (zie [Check-modus](#check-mode)) | `allowCheckMode` |
| **Laden uit opslag** | Vult de velden vanuit een [opgeslagen job](stored-jobs.html) | `allowStoredJobs` |
| **Herladen** | Laadt het formulier opnieuw, met de standaardwaarden | geen |

### Geschiedenis van het formulier

Vanaf 7.14.0 opent de knop **Geschiedenis**, naast **Favoriet**, een kaart die zegt hoe de uitvoeringen van het formulier zijn verlopen:

* **Duurt meestal**: de mediane duur van de laatste 50 geslaagde uitvoeringen, getoond vanaf de eerste. De tijd dat een uitvoering gepauzeerd was of op een goedkeuring wachtte telt niet mee, en een workflow met eigen goedkeuringen wordt weggelaten.
* **Slagingspercentage**: hoeveel van de uitvoeringen zijn geslaagd, over de dagen dat jobs worden bewaard ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Laatste uitvoeringen**: de laatste vijf die u mag zien, elk met een link naar de job, en **Alle uitvoeringen bekijken in Jobs** voor de rest. Een rol zonder `showJobs` ziet ze niet.

De twee cijfers tellen de uitvoeringen van iedereen, zonder iemand te noemen, en laten die in [check-modus](#check-mode) weg.

### Check-modus

Vanaf 7.13.0 voert de schakelaar **check mode**, rechts van **verbose**, het formulier uit als proefrun: er wordt niets gewijzigd, en de uitvoer toont de diff van wat zou wijzigen.

* **Waar hij geldt**: voor **Verzenden**, **Later uitvoeren (eenmalig)** en **Schedule (terugkerend)**, waar dan elke uitvoering van de planning een proefrun is. Ook elke stap van een multistep en elk knooppunt van een workflow is een proefrun, maar een projectknooppunt werkt zijn repository toch bij.
* **Waar niet**: de schakelaar is uitgeschakeld, met de reden als tooltip, voor Rundeck en Jenkins, workflowsjablonen van AWX, AWX-sjablonen zonder **Prompt on launch** voor het jobtype, en Semaphore-sjablonen die niet van Ansible zijn. Een proefrun die daar toch wordt gevraagd, wordt geweigerd of mislukt; het wordt nooit een echte run.
* **Als het formulier beslist**: een formulier met `check: true` of een veld `__check__` toont de schakelaar niet.
* **Hoe je hem herkent**: de pagina van de job toont een badge **Check-modus**, en de lijst met jobs zet `(check)` achter het jobtype.

### Keuzes bij het starten

Een formulier kan zijn gebruikers bij het starten een paar Ansible-opties laten kiezen, door een veld met een gereserveerde naam te declareren. De waarde van het veld gaat dan boven de eigen instelling van het formulier:

| Veldnaam | Overschrijft | Gebruikelijk veldtype |
|---|---|---|
| `__check__` | Check-modus, een proefrun die niets verandert | `checkbox` |
| `__diff__` | Diff-modus, die toont wat er zou veranderen | `checkbox` |
| `__limit__` | De hosts waarop het playbook draait | `text` of `enum` |
| `__tags__` | De tags die worden uitgevoerd | `text` of `enum` |
| `__inventory__` | De inventaris | `enum` |
| `__playbook__`, `__template__` | Het playbook, of de AWX- / AAP-sjabloon | `enum` |

Bijvoorbeeld een formulier dat een proefrun en een hostlimiet aanbiedt:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

De server accepteert deze namen alleen van een formulier dat ze als velden declareert, dus een start via de API kan ze niet op eigen houtje toevoegen. De eigenschappen die ze overschrijven, staan beschreven bij [Ansible-formulieren](../forms/ansible.html) en [AWX-formulieren](../forms/awx.html). Vanaf 7.13.0 is `__check__: true` de uitzondering: op een formulier zonder dat veld vraagt het om de [check-modus](#check-mode).

### Wat een start kan tegenhouden

Een start wordt niet altijd meteen een lopende job:

* **Ongeldige velden** : het formulier wordt niet verzonden, en elk veld dat zijn validatie niet doorstaat, toont waarom. Met [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid) is **Verzenden** uitgeschakeld tot ze geldig zijn (vanaf 7.13.0).
* **Launch-validatie** : staat [launch-validatie](../launch-validation/) op `enforce`, dan controleert de server de waarden opnieuw en weigert hij een start die de regels van het formulier overtreedt.
* **Goedkeuring** : een formulier met een [goedkeuringspunt](../forms/approval.html) maakt de job aan, die dan wacht in status `approve`; zie [Een job goedkeuren of afwijzen](#approve-or-reject-a-job).

Wanneer de job eindigt, versturen de [meldingen](../notifications/jobs.html) van het formulier hun mails en kanaalberichten, en worden zijn acties bij jobstatus uitgevoerd.

### Andere manieren om een job te starten

Een formulier kan ook een job starten zonder dat iemand op **Verzenden** drukt:

| Gestart door | Hoe | Pagina |
|---|---|---|
| Later uitvoeren of een cron-schema | **Later uitvoeren (eenmalig)** of **Schedule (terugkerend)** naast **Verzenden** | [Planningen](schedules.html) |
| Een script of een pipeline | `POST /api/v2/job` met een API-token | [Jobs in de REST API](../api/jobs.html) |
| Een AI-agent | De tool `launch_job` van de MCP-server | [MCP-tools](../mcp/tools.html) |
| Een gesprek | De chatassistent vult het formulier in en start het | [Chat-assistent](../chat/) |
| Een eerdere job | **Herstarten**, hieronder | [Een job herstarten](#relaunch-a-job) |

---

## Een job afbreken

**Afbreken** in het menu van de rij (⋮) in de lijst, of **Job afbreken** op de pagina van de job, stopt een job met status `running` of `paused`, en vanaf 7.14.0 een workflow die bij een van zijn goedkeuringsknooppunten wacht. Na je bevestiging markeert AnsibleForms de job om af te breken:

* **Een playbook**: de [AnsibleForms-runner](../rte/runner/) stopt de container van de job, de Node-runner het playbookproces met zijn forks, en de job eindigt als `aborted` (`Playbook was aborted by the operator`). Een job die nog op een runner wacht, wordt afgebroken voordat hij start.
* **Een sjabloonjob** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms vraagt de runner de job te annuleren of te stoppen, en de job eindigt als `aborted`. Weigert de runner, dan toont de uitvoer `Abort request denied`, gevolgd door `reverting abort request`, en blijft de job draaien. Een Jenkins-build die nog in de wachtrij staat, wordt eruit gehaald.
* **`workflow`**: de lopende jobs van knooppunten worden afgebroken en er start niets meer (zie [Een workflow uitvoeren](../workflows/running.html#abort)).
* **`multistep`**: de stap die draait, wordt ook afgebroken, de stappen die nog niet zijn gestart worden overgeslagen (`skipping: [Abort is requested]`), en de hoofdjob eindigt als `aborted`.

Je kunt je eigen jobs afbreken; een admin, of vanaf 7.3.0 een gebruiker van wie de rol `manageAllJobs` instelt, kan elke job afbreken. Met `showAllJobLogs` kan een gebruiker de jobs van andere gebruikers zien, niet afbreken.

Een formulier met `abortable: false` voorkomt dat zijn jobs worden afgebroken. Vanaf 7.14.0 geldt dat overal en voor iedereen behalve een admin: niemand anders heeft een knop **Afbreken**, en de API weigert het met `403`, ook voor een rol met `manageAllJobs`. Tot en met 7.13 verborg het alleen de knop op de eigen pagina van het formulier. Het formulier zoals het nu is beslist, ook voor een lopende job, en de jobs van een formulier dat is verwijderd of hernoemd, worden zoals gewoonlijk afgebroken. De [tijdslimiet van een gepauzeerde job](pausing.html#the-pause-time-limit) blijft gelden.

---

## Een job herstarten

**Herstarten** in het menu van de rij (⋮) in de lijst, of **Job herstarten** op de pagina van de job, start een nieuwe job vanuit een afgeronde job. Het wordt aangeboden bij elke job die niet `running` of `paused` is en niet op goedkeuring wacht, aan gebruikers van wie de rol de rolinstelling `allowJobRelaunch` instelt. Op de pagina van de job is **Job herstarten** een gewone knop, of een gesplitste knop met een pijltje zoals **Verzenden** van het formulier, als de job een tweede keuze biedt: [op zijn mislukte hosts](#relaunch-on-the-failed-hosts) of [vanaf zijn mislukte knooppunt](#relaunch-from-the-failed-node). Het hoofddeel is altijd de volledige herstart, en het menu van de rij in de lijst biedt alleen de volledige herstart.

De dialoog biedt:

* **Herstarten**: voert de job opnieuw uit met de waarden waarmee hij draaide, als een nieuwe job op jouw naam.
* **Uitgebreide modus**: herstart in verbose-modus; getoond met de rolinstelling `allowVerboseMode`.
* **Waarden bewerken voor herstarten**, en daarna **Bewerken & herstarten**: opent het formulier vooraf ingevuld met de waarden van de job, zodat je ze kunt wijzigen voordat je verzendt.

Vanaf 7.13.0 wordt een job die in [check-modus](#check-mode) draaide ook als proefrun herstart, en **Bewerken & herstarten** opent het formulier met **check mode** aan: zet hem daar uit om het formulier echt uit te voeren.

De build van een uitvoeringsomgeving start je alleen opnieuw vanaf de pagina van zijn job, en vereist in plaats daarvan de rolinstelling `allowRteBuild`.

Een herstart vereist ook dat het formulier het toestaat (`allowRelaunch`, standaard true) en dat de job **van jou** is, tenzij je admin bent of, vanaf 7.3.0, `manageAllJobs` hebt; `showAllJobLogs`, waarmee je tot en met 7.2 elke job kon herstarten, kan dat niet meer. Vanaf 7.12.0 is de knop grijs als het formulier het niet toestaat, of als het weg is of niet voor jou beschikbaar is, en zegt hij dat bij aanwijzen. Hoe een herstart tegen de regels van het formulier wordt gecontroleerd, en waarom een formulier met een wachtwoordveld hem kan weigeren, staat beschreven in [Opnieuw starten](../launch-validation/relaunching.html).

### Herstarten op de mislukte hosts

Vanaf 7.7.0 kan een job die op een deel van zijn hosts mislukte, alleen op die hosts opnieuw draaien, zonder de andere aan te raken.

Het pijltje van **Job herstarten** biedt dan **Op alle hosts**, de volledige herstart, en **Op mislukte hosts (N)**, met N de hosts waarop een taak mislukte of die onbereikbaar waren. Het wordt aangeboden bij een afgeronde job van deze soorten:

| Job | Zijn mislukte hosts komen uit | De herstart |
|---|---|---|
| Een playbook op een AnsibleForms-runner | De recap van zijn [gebeurtenissen](following.html#recorded-events), anders de `PLAY RECAP` van zijn uitvoer | Een nieuwe job, beperkt tot die hosts |
| Een jobtemplate op AWX, AAP of Ascender | De hostsamenvattingen van de job op die runner | De eigen herstart op mislukte hosts van het product, op de runner waarop de job draaide |

Een job die op één host draaide, of op elke host mislukte, houdt de gewone knop: een herstart van zijn mislukte hosts zou de volledige herstart zijn. Een fout die `ignore_errors` liet passeren, of die een `rescue` afhandelde, telt niet mee. Jenkins-, Semaphore- en Rundeck-jobs, workflow- en multistep-jobs, en de jobs van de knooppunten van een workflow worden niet op hun mislukte hosts herstart.

De herstart is een nieuwe job met dezelfde waarden als de job waar hij vandaan komt:

* **Hosts**: alleen de mislukte hosts, binnen de eigen limit van de job; een herstart van een herstart blijft binnen de hosts van de vorige.
* **Controles**: dezelfde goedkeuring, launch-validatie en rechten als de volledige herstart.
* **Dialoog**: hij toont de hosts voordat je bevestigt, zonder **Waarden bewerken voor herstarten**.
* **Jobpagina**: **herstart van** linkt naar de job, **opnieuw vanaf** toont **Mislukte hosts**, en **opnieuw uitgevoerde hosts** telt ze; wijs het aan om hun namen te lezen.
* **Uitvoer**: die begint met een regel zoals `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

Een mislukte host waarvan Ansible de naam als patroon zou lezen, met bijvoorbeeld een `*`, een `~` of een `[`, blijft buiten de herstart, en de uitvoer meldt dat in een `[WARNING]`-regel. Op een AnsibleForms-runner bereiken de hosts `ansible-playbook` als limitbestand, één host per regel, zodat een hostnaam met een komma of een dubbele punt één host blijft.

### Herstarten vanaf het mislukte knooppunt

Vanaf 7.7.0 kan een mislukte workflowjob opnieuw draaien vanaf het knooppunt dat mislukte, en houdt hij wat de knooppunten ervoor deden.

Het pijltje van **Job herstarten** biedt dan **Vanaf het eerste knooppunt**, de volledige herstart, en **Vanaf het mislukte knooppunt**. Welke workflowjobs het aanbieden:

| Workflowjob | Vanaf het mislukte knooppunt |
|---|---|
| Een AnsibleForms-[workflow](../workflows/) | De geslaagde knooppunten worden overgenomen, en de run begint bij het mislukte knooppunt (of de mislukte knooppunten) |
| Een Ascender-workflowjob | De eigen herstart van de mislukte knooppunten van Ascender, op de runner waarop de job draaide |
| Een AWX- of AAP-workflowjob | Niet aangeboden: alleen de volledige herstart |
| Een [multistep](../forms/multistep.html)-job (verouderd) | Niet aangeboden: alleen de volledige herstart |

De nieuwe job doorloopt dezelfde goedkeuring, launch-validatie en rechten als de volledige herstart, en zijn pagina toont de job waarvan hij een **herstart van** is, **Mislukte node** als **opnieuw vanaf**, en zijn **wachtende nodes**. Wanneer een AnsibleForms-workflow het aanbiedt, en wat wordt overgenomen, staat beschreven in [Een workflow uitvoeren](../workflows/running.html#relaunch-from-the-failed-node).

### Herstarten met vooraf ingevulde gegevens

**Bewerken & herstarten** opent het formulier met de URL-parameter `prefillJobId`, die je ook in een eigen link kunt gebruiken:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

Het formulier laadt de veldwaarden die bij job `61` zijn opgeslagen, en toont `Formulier vooraf ingevuld met de gegevens van de vorige job #61`. Verzenden start een nieuwe job, gecontroleerd zoals elke andere start. Het vooraf invullen volgt dezelfde regels als een herstart:

* **Wachtwoordvelden worden nooit opgeslagen**, dus ze worden nooit vooraf ingevuld: voer ze opnieuw in. Constanten worden ook niet opgeslagen.
* De rolinstelling `allowJobRelaunch` is vereist, en de job moet van jou zijn (of je bent admin of hebt `manageAllJobs`).
* Een formulier met `allowRelaunch: false` kan niet worden herstart of vooraf ingevuld:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

Een job van vóór de tijd dat de veldwaarden werden opgeslagen, kan niet vooraf worden ingevuld, en het formulier toont in plaats daarvan een fout:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Een job goedkeuren of afwijzen

Een job met een [goedkeuringspunt](../forms/approval.html) stopt met status `approve` en wacht. Vanaf 7.3.0 hebben alleen wie hem startte, zijn goedkeurders en de gebruikers die elke job mogen zien, hem in hun lijst.

**Goedkeuring beoordelen** beantwoordt haar: klik op de rij van de job, gebruik het rijmenu, of de knop op de pagina van de job. Het wordt aangeboden aan admins en aan de goedkeurders van de job: de rollen die de goedkeuring noemt en, vanaf 7.12.0, haar groepen, haar gebruikers en hun [gedelegeerden](../profile/approvals/delegating.html). Het dialoogvenster toont het bericht van de goedkeuring met de waarden van de job ingevuld, het formulier, de job-ID, wie hem startte en wanneer, en als ze van toepassing zijn, de goedkeuringen tot nu toe en wanneer ze verloopt.

* **Goedkeuren**: de job gaat verder en zijn status wordt weer `running`, tenzij hij nog andere goedkeurders nodig heeft of een volgende fase heeft.
* **Afwijzen**: de job eindigt als `rejected`, en zijn uitvoer vermeldt `rejected by <username>`. In een [workflow](../workflows/running.html#approvals) mislukt alleen het goedkeuringsknooppunt, en gaat de workflow verder.

Vanaf 7.12.0 kun je een opmerking toevoegen, en antwoorden vanuit Slack of vanuit een bericht in Teams, Telegram of je mail: zie [Een goedkeuring beantwoorden](../profile/approvals/answering.html), waar ook staat wie zijn eigen job niet mag goedkeuren.

Een job die op goedkeuring wacht, kan vanaf de pagina Jobs niet worden herstart of verwijderd; keur hem eerst goed of wijs hem af.

---

## Een job verwijderen

**Verwijderen** in het menu van de rij (⋮) in de lijst, of **Job verwijderen** op de pagina van de job, verwijdert na je bevestiging een job met zijn uitvoer. Een multistep-job verwijderen verwijdert ook zijn stappen. Om meerdere jobs tegelijk te verwijderen, vink je ze aan in de eerste kolom van de lijst en klik je op **Verwijderen (n)** erboven. Je kunt je eigen jobs verwijderen. Admins en, vanaf 7.3.0, gebruikers met de rolinstelling `manageAllJobs` kunnen elke job verwijderen; met `showAllJobLogs` kan dat niet meer. Een rol die `allowJobDeletion: false` instelt, verwijdert helemaal geen jobs, ook niet de eigen, zodat de jobgeschiedenis volledig blijft. Op de pagina van de job is de knop verborgen terwijl de job draait of wordt afgebroken (behalve voor admins en `manageAllJobs`) en terwijl hij op goedkeuring wacht; in de lijst zijn het menu-item en het selectievakje grijs voor een job die je niet kunt verwijderen.
