---
layout: default
title: "Een job volgen"
parent: "Jobs"
nav_order: 3
translated_from: cdf23c719811e199019a670ce0458da3f18ab80a
---

# Een job volgen
{: .no_toc }

Live uitvoer, extravars, filters en downloads
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Een job volgen

Klik je op een job, dan opent zijn pagina: zijn nummer als titel (**Job #73**), zijn acties ernaast en zijn uitvoer eronder.

![De uitvoer van een job](../assets/screenshots/job-output.jpg)

Vanaf 7.3.0 bestaat de pagina uit kaarten, en elke kaart klapt in onder haar kop:

| Kaart | Wat ze toont |
|---|---|
| **Overzicht** | Het formulier, de status en het type van de job als kop, en zijn feiten eronder: wat er draaide en op welke hosts, wie hem startte, en wanneer. Een job met een goedkeuring heeft hier ook zijn [fasen en stemmen](../profile/approvals/answering.html#who-voted) |
| **Workflow** | Bij een workflowjob, ook een workflowjob van AWX of AAP, de graaf en het aantal knooppunten (zie [De workflowgraaf](#the-workflow-graph)) |
| **Uitvoer** | De uitvoer van de job en de werkbalk ervan |

Een job die op AWX, AAP, Ascender, Jenkins, Semaphore of Rundeck draaide, toont daar zijn nummer als link naar zijn pagina in die tool, geopend in een nieuw tabblad. De link wordt bij de job bewaard, dus hij blijft werken wanneer de runner later wordt hernoemd of verwijderd.

De pagina wordt live bijgewerkt: de server stuurt een event telkens als een job wordt gestart, van status verandert, uitvoer schrijft of wordt verwijderd, en de pagina leest de job opnieuw, zodat de uitvoer groeit terwijl de job schrijft. De lijst met jobs wordt op dezelfde manier bijgewerkt.

Zolang je aan het eind van de uitvoer staat, volgt de pagina die naar beneden terwijl er nieuwe regels binnenkomen. Scrol omhoog om een eerdere regel te lezen, en de pagina blijft waar je bent: **Naar nieuwste** verschijnt dan onderaan over de uitvoer, en wordt **Nieuwe regels** zodra er meer zijn binnengekomen. Klik erop, of scrol terug naar het eind, om de nieuwe regels weer te volgen. De uitvoer op de pagina van het formulier, na **Verzenden**, en het [serverlog](../production/logs.html) volgen hun nieuwe regels op dezelfde manier.

De werkbalk van de uitvoer heeft:

| Knop | Wat het doet |
|---|---|
| **Toon extravars** | Toont de extravars waarmee de job draaide in een paneel over de uitvoer, met een schakelaar **JSON** / **YAML** en **Kopiëren** |
| **Toon artifacts** | Toont de artifacts van de job in hetzelfde paneel (zie hieronder) |
| **Parameters tonen** | Neemt bij een Jenkins-job de plaats in van **Toon extravars**: de waarden waarmee hij draaide, zijn buildparameters |
| **Payload tonen** | Neemt bij een Rundeck-job de plaats in van **Toon extravars**: de payload die hem werd gestuurd |
| **Hosts en taken** | Toont de hosts en taken van een playbook over de uitvoer (zie [Hosts en taken](#hosts-and-tasks)) |
| **Filter toepassen** | Verbergt de taken waarvan de naam overeenkomt met het uitvoerfilter; **Filter verwijderen** toont ze weer |
| **Uitvoer kopiëren** | Kopieert de uitvoer als platte tekst, met of zonder het filter |
| **Uitvoer downloaden** | Downloadt de uitvoer als `ansibleforms-job-<id>.txt` |

**Toon artifacts** wordt aangeboden bij elke job die geen sjabloonjob is, zoals een playbook op een AnsibleForms-runner of een workflow (leeg wanneer de playbooks geen artifacts met `set_stats` verzamelden), en bij een sjabloonjob die op AWX, AAP of Ascender draaide. Jobs van Semaphore, Rundeck en Jenkins hebben geen artifacts, dus daar wordt het nooit aangeboden.

Links in de werkbalk klapt de knop **Alles samenvouwen** elke sectie van de uitvoer in (elke play en taak) en wordt dan **Alles uitvouwen**, waarmee je ze weer uitklapt.

**Toon extravars** vereist de rolinstelling `showExtravars` en **Toon artifacts** de rolinstelling `showArtifacts` (zie [rolinstellingen](../repositories/role-options.html)). Waarden van wachtwoordvelden en sleutels die overeenkomen met [`MASK_EXTRAVARS_REGEX`](../customization/security.html#env_MASK_EXTRAVARS_REGEX), worden gemaskeerd.

Het filter wordt ingesteld met [`REGEX_FILTER_JOB_OUTPUT`](../customization/security.html#env_REGEX_FILTER_JOB_OUTPUT), standaard `\[low\]`. Zet `[low]` in de naam van een taak die veel ruis geeft, en **Filter toepassen** verbergt die taak en haar regels.

De pagina van een multistep-job toont elke stap onder de hoofdjob, onder elkaar, elk onder een titelbalk zoals **Stap 1 · Prepare the server (job-id 98)** met de status. Klik op een titel (of druk er op Enter of Spatie) om die uitvoer in te klappen, en nog eens om hem uit te klappen. AWX/AAP-workflows tonen ook de status van hun knooppunten.

[Workflowjobs](../workflows/running.html#the-job) bewaren de uitvoer van elk knooppunt in hun eigen uitvoer, onder een banner `WORKFLOW NODE` per knooppunt; ze tekenen hun graaf, live, en een klik op een knooppunt opent de uitvoer ervan.

---

## Tekst zoeken in de uitvoer

Vanaf 7.3.0 heeft de pagina van de job een zoekvak, **Zoeken in de uitvoer**, op de titelregel, links van de acties van de job. Elke plek waar de tekst in de uitvoer staat, wordt gemarkeerd, ongeacht hoofdletters, en de pagina gaat naar de eerste. **Enter** gaat naar de volgende, sterker gemarkeerd, en de werkbalk zegt welke van hoeveel het is (**2 van 4**), of **Niet gevonden**. Zoeken klapt eerst de uitvoer en haar secties uit, en terwijl de job draait worden ook de nieuwe regels doorzocht, zonder dat de pagina verspringt.

---

## Door een lange uitvoer bewegen

Vanaf 7.3.0 heeft een lange uitvoer, op de pagina van de job en onder een formulier na **Verzenden**, deze manieren om erdoorheen te gaan:

| Element | Wat het doet |
|---|---|
| Vaste koppen | De kop van een sectie (een knooppunt van een workflow, het playbook van de job, een stap van een multistep-job) blijft bovenaan staan terwijl de regels voorbij scrollen |
| **2 mislukt** | Telt de mislukte taken, zonder de fouten die Ansible moest negeren; elke klik gaat naar de volgende, uitgeklapt en gemarkeerd. Zonder mislukte taken telt **1 fout** in plaats daarvan de foutregels |
| Regelnummers | Elk regelnummer linkt naar zijn regel, zoals `#L45` in het adres: wie dat adres opent, scrolt naar de regel en ziet hem gemarkeerd |
| Knoppen omhoog en omlaag | Verschijnen rechtsonder zodra de pagina is gescrold, om terug te gaan naar het begin of naar het eind |
| **Bezig** en **Afbreken** | Terwijl de job draait, blijft onderaan het venster een balk met zijn status staan. **Afbreken** daar stopt de job meteen, terwijl **Job afbreken** bovenaan het eerst vraagt |

---

## Resultaten van taken

Vanaf 7.3.0 opent een resultaatregel van een host in de uitvoer van een playbook dat resultaat in een dialoogvenster **Resultaat van de taak**, zoals AWX dat doet. De regel, de body van het resultaat erna (`=> { ... }`) en de fout die vóór een mislukt resultaat is afgedrukt, lichten bij hover op als één blok, en een klik opent het dialoogvenster. Het werkt op de pagina van de job en onder een formulier na **Verzenden**, voor de jobs die [Hosts en taken](#hosts-and-tasks) hebben, omdat het resultaat uit dezelfde events komt. Het dialoogvenster heeft deze tabbladen:

| Tabblad | Wat het toont |
|---|---|
| **Details** | De status, host, play, taak, module, loop-item, starttijd, duur, returncode en het bericht |
| **JSON** en **YAML** | Het volledige resultaat van de module, gekleurd en met genummerde regels |
| **Standaarduitvoer** en **Standaardfout** | De `stdout` en `stderr` van het resultaat, als het die heeft |

Vanaf 7.5.0 wordt het volledige resultaat, en daarmee de tabbladen **JSON**, **YAML** en de uitvoertabbladen, opgeslagen ongeacht de verbositeit van de job, zoals in AWX; een AnsibleForms-runner ouder dan 7.5.0 slaat het alleen in verbose-modus op. Bij een taak met `no_log` censureert Ansible het resultaat, de argumenten van de module (`invocation`) en de eigen `_ansible*`-sleutels van Ansible worden weggelaten, worden waarden van sleutels die op een geheim lijken gemaskeerd, en wordt een resultaat afgekapt zodra het groter is dan 64 KB JSON.

---

## De workflowgraaf

Vanaf 7.3.0 schuift de graaf van een lopende workflow mee om het lopende knooppunt in beeld te houden. Scrol je de graaf weg, dan blijft hij waar je hem neerzet, met een knop **Lopende node volgen** om weer te volgen. Beweeg je over een knooppunt, dan verschijnt zijn kaart met de volledige naam en komen het knooppunt en zijn koppelingen op de voorgrond, met de rest van de graaf vervaagd. De graaf beweegt mee als je sleept, zoomt met het muiswiel of zijn knoppen **+** en **-**, heeft de knoppen **Aanpassen aan scherm** en **Volledig scherm**, en onder een formulier na **Verzenden** opent een klik op een knooppunt de uitvoer ervan, net als op de pagina van de job.

Een knooppunt dat een [herstart vanaf het mislukte knooppunt](../workflows/running.html#relaunch-from-the-failed-node) heeft overgenomen, is grijs, met *uit de vorige run* als status: het voerde in deze run geen job uit, dus het heeft geen uitvoer om te openen.

Vanaf 7.7.0 toont een Ascender-workflowjob ook wat Ascender aan zijn knooppunten toevoegt ([#1082](https://github.com/ansibleforms/ansibleforms/issues/1082)):

| Ascender-knooppunt | In de graaf | In de uitvoer |
|---|---|---|
| Een knooppunt met herhalingen | `↻ 1/3` na zijn status: de herhalingen die het deed, van de herhalingen die het mag doen | Een blok per poging, elk met `poging 2 van 3` in de kop |
| Een mislukte poging met nog een herhaling te gaan | **retrying**, niet mislukt, zolang de herhaling openstaat | Het blok van de mislukte poging |
| Een knooppunt overgenomen door een herstart | Grijs, *uit de vorige run* | Een banner `carried over`, met *uit de vorige run* in de kop |
| Een knooppunt dat als geslaagd is geforceerd | *geforceerd geslaagd*, en `Geforceerd: <reason>` op zijn kaart bij hover | |

---

## Hosts en taken

Sinds 7.3.0 legt een playbookjob die op een AnsibleForms-runner van 7.3.0 of later draaide, zijn gestructureerde events vast naast zijn tekstuitvoer: elke play, taak en elk hostresultaat, en de recap. Vanaf 7.5.0 heeft een job op AWX, AAP of Ascender ze ook. **Hosts en taken**, in de werkbalk van de uitvoer, toont ze in een paneel over de uitvoer, op de pagina van de job en onder een formulier na **Verzenden**. Het wordt aangeboden zodra de job events heeft, en het paneel volgt de job terwijl hij draait:

| Weergave | Wat ze toont |
|---|---|
| **Taak** | De hosts, elk met zijn aantallen (ok, changed, failed, unreachable, skipped, rescued, ignored), daarna de taken per play, elk met haar resultaten en haar tijd, of *niet uitgevoerd*. Een klik op een host toont alleen zijn resultaten, een klik op een taak opent het resultaat en het bericht van elke host |
| **Tijdlijn** | Elke taak als balk, zo lang als de traagste host erover deed, met de tijd in seconden en het totaal |

De tekstuitvoer blijft zoals hij is. Op een AnsibleForms-runner worden de events geschreven door zijn eigen callback-plugin `af_events`, op de andere worden ze uit de eigen events van de job gelezen, dus het playbook hoeft niet te veranderen.
