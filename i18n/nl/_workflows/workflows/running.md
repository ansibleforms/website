---
layout: default
title: "Een workflow uitvoeren"
nav_order: 4
translated_from: e7891abb83b04d3aa2070ca755fe5d694cc40a13
---

# Een workflow uitvoeren
{: .no_toc }

Start een workflow vanuit een formulier en volg hem op de jobspagina
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Het formulier

Een formulier van [type `workflow`](../forms/workflow.html) start een workflow, aangeduid met `workflow:` zoals een playbook: via zijn **bestand** in de map voor workflows, met de submappen (`team/deploy-app.yml`), of via de **naam** van de workflow in het bestand (`deploy-app`):

```yaml
- name: Deploy the app
  type: workflow
  workflow: team/deploy-app.yml
  roles:
    - admin
  fields:
    - name: app_name
      type: text
      default: orders-api
```

De velden van het formulier komen als extra vars bij elk knooppunt aan, en dat geldt ook voor zijn [`credentials`](../forms/workflow.html#workflow_credentials), onder de namen die het formulier ze geeft, zoals die van een multistep-formulier bij zijn stappen aankomen:

```yaml
- name: Provision NAS storage
  type: workflow
  workflow: nas.yml
  credentials:
    ontap: ontap_automation   # every node's playbook gets `ontap`
```

De eigen referenties van een knooppunt, ingesteld in het workflowbestand, komen onder hun eigen naam bij zijn playbook aan en winnen als beide dezelfde naam gebruiken. In het tabblad Visueel van een formulier in de designer is **Workflow** een lijst van de workflowbestanden van de designer.

Een bestandsnaam alleen wordt ook in een submap gevonden, zolang maar één bestand die naam heeft. Twee workflows met dezelfde naam houden een formulier tegen dat de workflow op naam aanduidt, en de designer waarschuwt wanneer je de tweede opslaat: hernoem er een, of verwijs naar het bestand. Naar een bestand met meerdere workflows kun je niet verwijzen: noem de workflow die moet draaien. Een workflow die niet gevonden wordt, laat de job mislukken, met de reden in de uitvoer.

---

## De job

Een workflowjob draait op de controller, en elk playbookknooppunt draait als een eigen job, een kind van de workflowjob, zoals de stappen van een multistep-formulier: een playbook uit de designer op een AnsibleForms-runner, of, bij een knooppunt met een `runner:`, de sjabloon of job van die runner op AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins (zie [Waar een knooppunt draait](designer.html#where-a-node-runs)). De pagina van de job tekent de workflow, live: elk knooppunt gekleurd naar zijn status, de koppelingen die afgingen en de knooppunten die niet zullen draaien. De gegevens bovenaan noemen de workflow in plaats van een playbook.

- **Klik op een knooppunt** dat klaar is om de uitvoer in een dialoog te openen.
- **De uitvoer** bevat de uitvoer van elk knooppunt onder een banner `WORKFLOW NODE [identifier] (status) #n`, in de volgorde waarin de knooppunten klaar waren. Eronder zegt een voorwaardelijke koppeling die niet is gevolgd waarom, zoals `skipping: [deploy-prod] target_env ≠ prod`.
- **Toon extravars** en **Toon artifacts**, in de kop van elk knooppunt in de uitvoer en in de dialoog die je vanuit de graaf opent, tonen de eigen extravars en artifacts van dat knooppunt (`{}` als er geen zijn), als JSON of YAML, met een knop Kopiëren.

De extravars van een knooppunt bevatten wat de knooppunten ervoor doorgaven, en zijn artifacts wat zijn playbook met `set_stats` verzamelde. De twee knoppen volgen de [rolinstellingen](../repositories/role-options.html) `showExtravars` en `showArtifacts`. Dezelfde gegevens komen uit `GET /api/v2/job/{id}/node/{nodeId}`, voor iedereen die de job mag zien.

De job mislukt wanneer een knooppunt mislukte en niets dat opving, volgens de regel van AWX; anders slaagt hij.

---

## Goedkeuringen

Een goedkeuringsknooppunt houdt de workflowjob vast tot iemand antwoordt. Bereikt de workflow een goedkeuringsknooppunt, dan wordt de status van de job **Wacht op goedkeuring**: dat zie je bij de bel en op de pagina van de job, net als bij een [goedkeuringspunt](../forms/approval.html) van een formulier. De naam van het knooppunt is de titel van de goedkeuring en de beschrijving het bericht; de rest komt uit `approval` van het formulier:

- haar `roles`, en vanaf 7.12.0 haar `groups` en `users`, bepalen wie hem kan goedkeuren of afwijzen, en `allowSelf` of degene die de job startte hem ook mag goedkeuren;
- haar `required`, `timeout` en `onTimeout` (vanaf 7.12.0) zeggen hoeveel er moeten goedkeuren en hoelang ze wacht, tenzij het knooppunt een eigen `required_approvals`, `timeout` en `on_timeout` instelt (zie [Soorten knooppunten](file.html#node-types)); zonder een ervan geldt vanaf 7.14.0 de [tijdslimiet](../forms/approval.html#a-time-limit) van de instantie;
- haar `stages` (vanaf 7.12.0) worden bij elk goedkeuringsknooppunt doorlopen, en het eigen quorum en de eigen time-out van het knooppunt worden dan niet gebruikt;
- naar zijn `notifications` en `channels` wordt het verzoek gestuurd.

Een workflowformulier zonder `approval` houdt de job nog steeds vast bij een goedkeuringsknooppunt, maar dan kan alleen een admin hem goedkeuren. Een workflowjob wacht op één goedkeuring tegelijk: andere goedkeuringsknooppunten die intussen worden bereikt, sluiten erachter aan in de rij, terwijl de andere takken doorlopen.

- **Goedgekeurd**: het knooppunt slaagt en de workflow gaat verder langs zijn *bij succes*-koppelingen.
- **Afgewezen**: het knooppunt mislukt en de workflow gaat verder langs zijn *bij fout*-koppelingen.
- **Verlopen** zonder antwoord: ook dan mislukt het knooppunt, of het slaagt als de time-out ervan goedkeurt.

---

## Afbreken

**Afbreken** op een lopende workflowjob stopt hem: de lopende jobs van knooppunten worden afgebroken, er start niets meer, en een goedkeuring waarop hij wacht wordt geannuleerd. Vanaf 7.14.0 heeft een workflowjob die op een goedkeuring wacht ook **Afbreken**, voor wie [de job mag afbreken](../jobs/actions.html#abort-a-job), niet voor iemand die hem alleen mag goedkeuren; laat tot en met 7.13 de goedkeuring afwijzen, of breek de job af via de [API](../api/jobs.html). Wil je een workflow vasthouden in plaats van stoppen, [pauzeer hem](../jobs/pausing.html) dan (vanaf 7.10.0): zijn lopende knooppunten lopen af, en er start niets meer tot hij wordt hervat.

---

## Herstarten vanaf het mislukte knooppunt

Vanaf 7.7.0 kan een mislukte workflowjob worden herstart vanaf zijn mislukte knooppunt, met de geslaagde knooppunten overgenomen. **Job herstarten** op de pagina van de job heeft dan een pijltje met **Vanaf het eerste knooppunt**, de volledige herstart, en **Vanaf het mislukte knooppunt**. De nieuwe job doorloopt dezelfde goedkeuring, launch-validatie en rechten als elke [herstart](../jobs/actions.html#relaunch-a-job):

- **De geslaagde knooppunten** voeren niets uit. De graaf toont ze grijs, *uit de vorige run*, en de uitvoer heeft voor elk een banner `WORKFLOW NODE [identifier] (successful) #n carried over`, zonder uitvoer van het knooppunt om te openen.
- **Wat ze doorgaven** bereikt nog steeds de knooppunten erna: hun `set_stats`-artefacten worden bij de job bewaard en doorgegeven.
- **De run begint** bij het mislukte knooppunt (of de mislukte knooppunten) en gaat verder langs de links van de workflow, zoals een eerste run.
- **De pagina van de job** toont de job die hij opnieuw uitvoerde als **herstart van**, **Mislukte node** als **opnieuw vanaf**, en zijn **wachtende nodes**. Zijn uitvoer begint met `ok: [Relaunch of job N from its failed node: 2 node(s) carried over]`.

Een AnsibleForms-workflowjob biedt **Vanaf het mislukte knooppunt** alleen aan als aan elk van deze voorwaarden is voldaan; anders is **Job herstarten** de gewone knop:

| Voorwaarde | Waarom |
|---|---|
| De job mislukte, met een knooppunt dat mislukte en een dat slaagde | Zonder knooppunt om over te nemen is het de volledige herstart |
| De job draaide op 7.7.0 of later | Vanaf 7.7.0 bewaart een workflowjob elk knooppunt zoals het eindigde, met wat het doorgaf |
| De workflow is dezelfde als toen de job draaide | De job bewaart er een hash van: een gewijzigd knooppunt, link, extra var of naam biedt alleen de volledige herstart |

Een workflowjob die op Ascender draaide, gebruikt de eigen herstart van de mislukte knooppunten van Ascender, die de geslaagde knooppunten op dezelfde manier overneemt. AWX en AAP hebben zo'n herstart niet, dus hun workflowjobs bieden alleen de volledige herstart, net als multistep-jobs.
