---
layout: default
title: "Runnerinstellingen"
parent: "Een runner verbinden"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# De instellingen van een runner
{: .no_toc }

Tabbladen, instellingen van een AnsibleForms-runner, en Verbinding testen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabbladen

De pagina van een runner toont zijn velden in tabbladen, plus wat erop draait:

| Tabblad | Wat het bevat |
|---|---|
| Details | De naam, de beschrijving, het **Type** en de **Versie**, daarna de schakelaars **Standaard** en **Ingeschakeld**. Voor een AnsibleForms-runner ook zijn **Modus**, de `RTE_MODE` waarmee hij draait (zie [Modi](../rte/modes.html)), en in een socketmodus zijn **Verbinding** |
| Instellingen | Alleen van een AnsibleForms-runner: zijn **Standaardimage**, zijn **Image** en zijn instellingen (zie [Het tabblad Instellingen](#the-settings-tab)) |
| Referenties | De **Referentie** waarmee hij zich aanmeldt, een referentie uit Verbindingen > Referenties van het type van de runner, die het token of de aanmelding en het adres van de server bevat. Die van een AnsibleForms-runner bevat zijn `RTE_TOKEN`, en zijn adres tenzij hij uitgaand is. **Project** voor Semaphore, Rundeck en Jenkins |
| Formulieren | De formulieren die erop draaien, en hoe: **Noemt hem** of **Als standaardrunner**. Een rij opent het formulier |
| Jobs | De laatste 100 jobs die erop draaiden, met hun status, start, einde en duur. Een rij opent de job |

Elk tabblad heeft een eigen adres, zoals `/settings/runners/<id>/rte` voor Instellingen, zodat een link of een bladwijzer het opent. Een runner zonder dat tabblad opent op Details.

**Naam** is de naam waarmee de runner zich aanmeldt, zijn `RTE_NAME`. Zet na een hernoeming hier `RTE_NAME` op de nieuwe naam waar de runner draait en herstart hem, anders vraagt een runner met een `CONTROLLER_URL` om als nieuwe runner aan te sluiten onder de oude naam. Wijzig ook de `runner:` van de formulieren die hem noemen. Vanaf 7.14.0 volgen de jobs die hij draaide de nieuwe naam; tot en met 7.13 houden ze de oude.

**Type** en **Modus** zijn alleen-lezen: een runner houdt zijn type, en zijn modus is die waarmee hij is aangesloten. **Versie** is de release van een AnsibleForms-runner, een streepje tot hij verbinding maakt; bij een ander product de versie die de laatste verbindingstest las.

**Verbinding** is een badge, **Verbonden** of **Niet verbonden**. Bij aanwijzen toont **Verbonden** de controller-node die zijn socket vasthoudt, de release van de runner, en hoeveel van zijn jobs draaien. **Niet verbonden** betekent dat geen enkele controller-node een socket naar hem vasthoudt: controleer of de runner draait, zijn adres of `CONTROLLER_URL`, en zijn token.

De twee schakelaars van het tabblad Details zijn velden als de andere, weggeschreven door **Opslaan**. **Standaard** maakt de runner de standaard van zijn type; hij wordt uitgezet door een andere runner de standaard te maken. **Ingeschakeld** schakelt de runner in of uit: uitgeschakeld gaat er geen job naartoe, ook niet als standaard van zijn type (zie [Standaard en Ingeschakeld](list.html#default-and-enabled)).

Een runner die vroeg om aan te sluiten, opent met een geel vak, **Deze runner vraagt om lid te worden**, met zijn vingerafdruk en wat hij over zichzelf zei, en **Goedkeuren** en **Afwijzen** (zie [Een runner goedkeuren](list.html#approving-a-runner)). Een runner uit de [config seed](../seed/) vermeldt dat boven aan zijn pagina, en is alleen-lezen. Zonder de rol **admin** is de pagina van elke runner alleen-lezen.

---

## Het tabblad Instellingen

Het tabblad Instellingen beheert een AnsibleForms-runner vanuit de controller, zonder de omgeving te bewerken waar hij draait.

**Instellingen.** Een runner in uitgaande of inkomende modus heeft vier instellingen, elk standaard leeg:

| Instelling | Hetzelfde als | Wat ze doet |
|---|---|---|
| Max. gelijktijdige jobs | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Hoeveel playbooks hij tegelijk draait, standaard `10` en hooguit `10000`; `0` stelt geen limiet in |
| Cache voor jobbestanden | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Hoeveel van de jobbestanden die de controller hem stuurde hij bewaart, in MB, standaard `1024` en hooguit `1048576`; `0` bewaart niets |
| Wachttijd bij stoppen | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Hoelang een stoppende [Node-runner](../rte/run.html) op zijn lopende playbooks wacht, standaard `25` seconden en hooguit `86400`. De AnsibleForms-runner gebruikt dit niet: de containers van zijn jobs lopen door terwijl hij herstart |
| Jobbestanden | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Overdracht**: de controller stuurt de bestanden van een job met de job mee. **Lokaal**: hij draait vanuit zijn eigen gekoppelde mappen |

**Welke waarde wint.** Een waarde op de pagina wint van dezelfde variabele die op de runner is ingesteld. Een veld dat leeg blijft, gebruikt de eigen variabele van de runner, anders de standaard. Onder elk veld zegt de pagina welke: **Overschrijft RTE_MAX_JOBS op de runner (3).**, of **Leeg: de runner gebruikt zijn eigen RTE_MAX_JOBS, 3.**; de placeholder toont de waarde waarvoor een leeg veld staat.

**Hoe ze de runner bereiken.** De instellingen worden met de runner in de database van de controller opgeslagen. De controller stuurt ze over de socket van de runner wanneer die verbinding maakt en telkens wanneer ze worden opgeslagen, en de runner past ze meteen toe: een kleinere cache wordt ingekort, een nieuwe limiet telt vanaf de volgende job. De runner bewaart ze alleen in het geheugen en schrijft geen bestand: na een herstart krijgt hij ze opnieuw als hij verbinding maakt, vóór zijn eerste job.

Een Node-runner in databasemodus (verouderd) heeft geen socket: hij leest deze instellingen uit zijn eigen variabelen, en het tabblad vermeldt dat.

**Standaardimage.** Vanaf 7.9.0 heeft een verbonden [runner](../rte/runner/), die elke job in een eigen container draait, een **Standaardimage** op dit tabblad: het image waarin zijn jobs draaien als hun formulier er geen noemt. Het biedt `rte-full`, `rte-core` en de uitvoeringsomgevingen van de Designer met een geslaagde build. Blijft het op **Zijn eigen image (RTE_IMAGE)**, dan draaien de jobs in de `RTE_IMAGE` van de runner. Een formulier noemt zijn eigen image met `executionEnvironment` (zie [Zijn uitvoeringsomgeving](../forms/ansible.html#its-execution-environment)). Een Node-runner draait elke job in zijn eigen image, dus zijn tabblad heeft dat veld niet.

**Image.** Het image dat is gekozen toen de runner in de interface werd toegevoegd, om zijn container van te starten, met een knop om het te kopiëren. Het is een notitie: wat de runner draait, wijzig je waar hij draait.

---

## Verbinding testen

De knoppen rechtsboven werken op de runner zoals hij is opgeslagen. Naast **Opslaan** staan **Verbinding testen** en **Verwijderen**, en op het tabblad Referenties **Referentie toevoegen**, dat een referentie van het type van de runner aanmaakt en kiest. Een token of wachtwoord wordt na het opslaan nooit meer getoond: wijzig het op de referentie.

**Verbinding testen** controleert of de runner antwoordt en zijn token of aanmelding accepteert, en zegt dat in een bericht: **Runner verbinding is OK**, of waarom het mislukte. Voor een AnsibleForms-runner voegt het bericht zijn release en de controller-node die zijn socket vasthoudt toe, en voor een Node-runner zijn versie van ansible-core. Er draait geen job. Voor een AnsibleForms-runner controleert het ook het contract dat de runner spreekt (zie [Het contract](../rte/images.html#the-contract)):

| Modus | Wat de test leest | Wanneer hij mislukt |
|---|---|---|
| Uitgaand of Inkomend | Wie zijn socket vasthoudt, zoals elke controller-node dat vastlegt, en wat de runner zei toen hij verbinding maakte. Hij roept niets aan | Geen enkele controller-node houdt een socket naar hem vast: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, of voor een inkomende, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Of de runner spreekt een ander contract dan 3 |
| Database (verouderd) | De `/rte/v1/health` van de runner, aangeroepen met zijn token | De runner antwoordt niet op zijn adres, weigert het token, of spreekt een ander contract dan 2 |

Vanaf 7.14.0 mislukt de test ook voor een runner die verbonden is maar zijn engine (Docker, Podman of Kubernetes) niet kan gebruiken, bijvoorbeeld met een verkeerde `ENGINE_SOCKET_GID`, en geeft hij de reden: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. De pagina **Status** zegt er dan **cannot run jobs** bij. De runner zelf moet van 7.14.0 of later zijn: een oudere meldt het niet, en zijn test zegt OK.

De badge **Verbinding** van het tabblad Details toont de socketstatus zonder test: een runner die zijn engine niet kan gebruiken, is daar **Verbonden**.
