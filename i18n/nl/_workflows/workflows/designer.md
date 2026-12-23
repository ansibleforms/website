---
layout: default
title: "Bewerken in de designer"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Bewerken in de designer
{: .no_toc }

Teken een workflow en probeer hem uit zonder iets te starten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De sectie Workflows

**Ontwerper > Workflows** toont de workflowbestanden in een bestandsverkenner, met de tabbladen YAML, Visueel en Voorbeeld die elke sectie van de [designer](../designer/) heeft.

- **Nieuwe workflow** in de werkbalk maakt een workflowbestand aan, met een lege workflow om mee te beginnen.
- **YAML** toont het bestand zoals het geschreven is. Commentaar en de volgorde van de sleutels blijven ook in de andere tabbladen behouden.
- **Visueel** tekent elke workflow van het bestand als een graaf, met de naam en beschrijving eronder. Een bestand met twee workflows toont ze allebei, onder elkaar, elk met **Workflow verwijderen**.
- **Voorbeeld** is een proefrun van de workflow: zie [Uitproberen](#trying-it-out).

Problemen staan boven de graaf, elk met een link die de YAML op de juiste regel opent: een koppeling naar een knooppunt dat niet bestaat, een lus, een playbook, inventaris, referentie, runner of repository die de designer niet kent.

---

## De graaf

De graaf lees je van links naar rechts, van **START** tot de laatste knooppunten. Elk knooppunt toont zijn identifier en daaronder wat het uitvoert; de koppelingen zijn gekleurd naar wat ze laat afgaan, zoals de legenda in de graaf aangeeft: bij succes, bij fout, altijd en, vanaf 7.12.0, bij voorwaarde. Beweeg je over een voorwaardelijke koppeling, dan zie je haar voorwaarde.

- **Klik op START** om een eerste knooppunt toe te voegen: een knooppunt zonder ouder, dat draait zodra de workflow start.
- **Klik op een knooppunt** om het te bewerken.
- **Klik op een koppeling** om te wijzigen wat haar laat afgaan, met de voorwaarde als ze voorwaardelijk is, of om haar te verwijderen.

---

## Een knooppunt toevoegen

Een nieuw knooppunt voeg je toe met een wizard. Klik op START voor een eerste, of op een knooppunt en, op het tabblad **Daarna** ervan, op een knop onder **Koppelen aan een nieuw knooppunt:**: **Bij succes**, **Bij fout**, **Altijd** of **Bij voorwaarde**.

1. **Wat het uitvoert**: de identifier van het knooppunt, **Voert uit** (wat voor knooppunt het is en, bij een playbookknooppunt, waar het draait) en wat het uitvoert: een playbook of een sjabloon of job, een workflow, een goedkeuring, of een repository. Een goedkeuring heeft haar **Time-out (seconden)**, **Vereiste goedkeuringen** en **Bij time-out**; de andere de voorwaarde (**Draait als**) en **Waarden uit** (zie [Eigen sleutels van AnsibleForms](file.html#ansibleforms-own-keys) en [Waar een knooppunt draait](#where-a-node-runs)).
2. **Hoe het draait**, voor een knooppunt dat een playbook, een sjabloon of een job uitvoert: de uitvoeringsinstellingen (zie [het workflowbestand](file.html#run-settings)). Bij een playbookknooppunt zijn dat de **Repository** waaruit zijn playbook draait (bij meerdere playbookrepositories; **Repository van deze workflow (name)** is die waarin het workflowbestand staat), de inventaris, de referenties, de limiet, de tags, de uitgebreidheid, check- en diff-modus.
3. **Waar het heen gaat**: het knooppunt waarna het draait, waarbij het afgaat, met de voorwaarde van een koppeling **Bij voorwaarde**, en **Alle ouders moeten samenkomen**.

**Aanmaken** voegt het knooppunt toe aan de YAML.

---

## Waar een knooppunt draait

**Voert uit** zegt wat een knooppunt uitvoert en waar, in één lijst: **Playbook op een AnsibleForms-runner**, **Sjabloon op AWX**, **Sjabloon op Semaphore**, **Job op Rundeck**, **Job op Jenkins**, en daarna **Workflow**, **Goedkeuring** en **Repository-pull**.

| Voert uit | Het veld eronder | Runner |
|---|---|---|
| **Playbook op een AnsibleForms-runner** | **Playbook**: een playbook uit de designer | **De standaardrunner**, of een AnsibleForms-runner op naam |
| **Sjabloon op AWX** (inclusief AAP en Ascender) | **Sjabloon**: de naam van de sjabloon, getypt | de AWX-runners, elk met zijn variant |
| **Sjabloon op Semaphore** | **Sjabloon**: de naam van de sjabloon, getypt | de Semaphore-runners |
| **Job op Rundeck** | **Job**: de naam van de job, getypt | de Rundeck-runners |
| **Job op Jenkins** | **Job**: de naam van de job, getypt | de Jenkins-runners |

- **Playbook op een AnsibleForms-runner** wordt altijd aangeboden; de andere alleen wanneer de instantie een [runner](../runners.html) van dat type heeft.
- **Runner** toont alleen de runners van dat type, met de standaardrunner gemarkeerd en vooraf geselecteerd (of anders de eerste op naam).
- Kies je een andere plek, dan wordt gewist wat het knooppunt uitvoert, zodat je dat opnieuw kiest.
- Een knooppunt waarvan de designer de runner niet kent, toont **Sjabloon of job op** die runner.

Het workflowbestand verandert niet: zo'n knooppunt is een `job_template`-knooppunt met een `runner:` (zie [Eigen sleutels van AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Een knooppunt bewerken

Een klik op een knooppunt opent het dialoogvenster ervan, met vier tabbladen, of drie voor een knooppunt dat geen playbook, sjabloon of job uitvoert:

| Tabblad | Wat erin staat |
|---|---|
| **Wat het uitvoert** | De identifier, **Voert uit**, wat het uitvoert, de runner van een playbook, sjabloon of job, **Draait als** en **Waarden uit**; bij een goedkeuring de time-out en de vereiste goedkeuringen |
| **Hoe het draait** | De uitvoeringsinstellingen, met de **Repository** van een playbookknooppunt; referenties kies je uit een lijst, elk toegevoegd zodra je haar kiest |
| **Draait na** | De koppelingen naar het knooppunt toe, en **Alle ouders moeten samenkomen** |
| **Daarna** | De koppelingen vanuit het knooppunt, met **Koppelen aan een bestaand knooppunt:** en **Koppelen aan een nieuw knooppunt:** |

**Tonen in YAML** opent de YAML op het knooppunt, en **Knooppunt verwijderen** verwijdert het samen met zijn koppelingen. Elke wijziging wordt meteen naar de YAML geschreven; **Opslaan** slaat het bestand op.

---

## Uitproberen

Het tabblad **Voorbeeld** speelt de workflow door zonder iets te starten, volgens de regels van AWX. Elk knooppunt begint als een succes. Klik op een knooppunt om het te laten mislukken, en klik nog eens om het weer te laten slagen; de graaf toont dan welke knooppunten zouden draaien, welke niet zouden draaien en of de workflow zou mislukken. Een voorwaardelijke koppeling begint als niet kloppend; klik erop om haar op **klopt** te zetten en weer terug. **Herstellen** laat elk knooppunt weer slagen.
