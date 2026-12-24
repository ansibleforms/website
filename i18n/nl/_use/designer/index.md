---
layout: default
title: "Designer"
nav_order: 6
has_children: true
has_toc: false
permalink: /designer/
translated_from: 5f9e2b8dd0243955e6370eb148ef759aaa1c8e99
---

# Designer
{: .no_toc }

Bewerk formulieren, playbooks, inventarissen en workflows in de browser
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor formulierauteurs: de secties van de designer, en wat elk van hun tabbladen toont.

De designer vereist de [rolinstelling](../repositories/role-options.html) `showDesigner`. Hij bewerkt één item tegelijk, een formulier, een playbook of een workflowbestand, met zijn secties in het linkermenu. Elk soort bestand vereist ook een eigen instelling, die allemaal standaard aanstaan: `allowPlaybookDesign` voor de **Playbooks**, `allowWorkflowDesign` voor de **Workflows**, `allowInventoryDesign` voor de **Inventarissen**, `allowVarsFileDesign` voor de **Variabelenbestanden** en `allowRteDesign` voor de **Uitvoeringsomgevingen** (er een bouwen vereist `allowRteBuild`, alleen voor admins tenzij een rol het geeft). Zonder die instelling is de sectie alleen-lezen en weigert de server de bestanden op te slaan, aan te maken, te verwijderen of te pushen; formulieren en workflows kunnen ze nog wel kiezen. De **Formulieren**, **Categorieën** en **Constanten** vereisen op dezelfde manier `allowFormDesign`: zonder die instelling zijn ze alleen-lezen, en weigert de server ze op te slaan, te pullen of te pushen. Een rol kan ook de formulieren, playbooks en workflows van andere teams verbergen: zie [Beperkte ontwerpers](#limited-designers). Er bewerkt maar één persoon tegelijk: zie [De designer-vergrendeling](lock.html).

---

## De secties

Elke sectie bewerkt één soort bestand, lokaal bewaard of in een [repository](../repositories/):

| Sectie | Wat ze bewerkt |
|---|---|
| **Formulieren** | De formulierbestanden |
| **Categorieën** | De categorieën, in één bestand of verspreid over meerdere (zie [Rollen, categorieën en constanten](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constanten** | De constanten, in één bestand of verspreid over meerdere, zoals de categorieën |
| **Variabelenbestanden** | De variabelenbestanden die formulieren laden |
| **Playbooks** | De playbooks die formulieren en workflows uitvoeren: die van de eerste playbookrepository, daarna elke andere in een map met haar naam |
| **Inventarissen** | De inventarissen: `inventory.yaml`, `group_vars` en `host_vars` |
| **Workflows** | De [workflow](../workflows/)bestanden |
| **Uitvoeringsomgevingen** | De [uitvoeringsomgevingen](../rte/designer.html#build-it-in-the-designer) die een builder bouwt, vanaf 7.9.0 |

Elke sectie toont haar bestanden in een bestandsverkenner naast haar editor en opent het eerste; een sectie die nog geen bestanden heeft, zegt dat. Vanaf 7.10.0 telt het linkermenu de items van elke sectie zolang de designer aan staat.

---

## De bestandsverkenners

Vanaf 7.9.0 werkt de bestandsverkenner van elke sectie op dezelfde manier, met dezelfde knoppen in zijn kop.

| Knop | Wat hij doet |
|---|---|
| **>** | Klapt de verkenner weg om de editor ruimte te geven; dezelfde knop brengt hem terug |
| **Alles inklappen** | Klapt elke map in, en klapt ze weer allemaal uit zodra ze allemaal ingeklapt zijn |
| **Zoeken** | Het vergrootglas opent een vak dat de bestanden op naam filtert |
| **Nieuwe map**, **Nieuw bestand** | Een map of een bestand op het pad dat je typt; bij de Inventarissen binnen de geselecteerde inventaris, bij de Uitvoeringsomgevingen een nieuwe definitie. In de secties met bestanden op meerdere plaatsen (lokale bestanden, repositories) vraagt het dialoogvenster ook waar het heen gaat |
| **Nieuwe inventaris** | Alleen bij de Inventarissen: een nieuwe [lokale inventaris](#local-inventories) |

Het bestand waarop je klikt, opent in de editor, en een bestand wordt verwijderd met de rode **×** op zijn rij, na een vraag met zijn naam. Een map blijft bestaan zodra er een bestand in is opgeslagen. Een nieuw bestand verschijnt meteen in de verkenner en wordt geschreven met **Opslaan**; zijn rode **×** of **Terugzetten** verwerpt het. Bij de Formulieren, Categorieën en Constanten verdwijnt een verwijderd bestand bij de volgende keer **Opslaan**; in de andere secties wordt het meteen verwijderd. Opslaan over een bestand dat intussen veranderde, in een ander tabblad of door een pull, wordt geweigerd: laad het eerst opnieuw. Inventarissen toont elke inventaris met zijn bestanden in `group_vars` en `host_vars`, en Uitvoeringsomgevingen elke definitie. Bij de Formulieren opent een rechtermuisklik op een map, een bestand of een formulier een menu om het te hernoemen, te dupliceren, te verplaatsen, te downloaden of te verwijderen, voor zover dat kan; een formulier kun je ook naar een ander bestand slepen.

Het zoekvak op de titelregel vindt een tekst in de YAML die open is: het markeert elke plek waar die voorkomt. Het werkt op het tabblad **YAML**, zodra de designer-vergrendeling van jou is.

---

## De tabbladen

Elke sectie heeft dezelfde drie tabbladen, allemaal op dezelfde YAML: een wijziging in het ene is te zien in de andere, en **Opslaan** slaat haar op.

- **YAML** is het bestand zoals het geschreven is.
- **Visueel** bewerkt het met velden. Alleen de sleutels die een wijziging raakt, veranderen, dus commentaar en de rest blijven zoals ze geschreven zijn.
- **Voorbeeld** toont wat het doet, en bewerkt niets. Bij de Uitvoeringsomgevingen heet het **Bestanden**.

Wat de tabbladen Visueel en Voorbeeld tonen, per sectie:

| Sectie | Visueel | Voorbeeld |
|---|---|---|
| **Formulieren** | De instellingen en de velden van het formulier, met lijsten van de playbooks (en hun repository), inventarissen en workflows van de designer | Het formulier zoals het nu is, niet-opgeslagen wijzigingen inbegrepen; verzenden voert niets uit |
| **Categorieën** | De categorieën als tabel, bewerkbaar | Het menu van de pagina Formulieren, daaruit opgebouwd |
| **Constanten** | De constanten als overzicht, bewerkbaar (een sleutel verplaats je met de pijltjestoetsen) | Elke constante met haar verwijzing, `$(NAME)`, om te kopiëren, en de formulieren die haar gebruiken |
| **Variabelenbestanden** | De variabelen, bewerkbaar | Elke variabele met haar verwijzing in een playbook, {% raw %}`{{ name }}`{% endraw %}, om te kopiëren, en de formulieren die het bestand laden |
| **Playbooks** | De plays: van elke play de naam, hosts, **Become**, **Facts verzamelen** en rollen, en de taken, elk met module en argumenten | Het overzicht van het playbook: de plays, met hun hosts, rollen en taken, en de playbooks die het importeert |
| **Inventarissen** | De groepen, hun subgroepen, hun hosts, en de variabelen die elk instelt | De inventaris als boom, met zijn `group_vars` en `host_vars` |
| **Workflows** | De graaf van de workflow, om [hem te bewerken](../workflows/designer.html) | Een [proefrun](../workflows/designer.html#trying-it-out): klik op een knooppunt om het te laten mislukken |
| **Uitvoeringsomgevingen** | De velden van de definitie: basisimage, versies, collections, packages, registry en ondertekeningssleutel | **Bestanden**: het Dockerfile waaruit ze bouwt, en de bestanden die het kopieert |

Kan de YAML niet worden gelezen, dan zeggen de tabbladen Visueel en Voorbeeld waarom, met **Tonen in YAML** om de YAML op de regel te openen.

---

## De werkbalk

Vanaf 7.9.0 heeft elke sectie dezelfde werkbalk: dezelfde actie heeft in elke sectie hetzelfde pictogram, op dezelfde plaats. Een knop die een sectie heeft, wordt altijd getoond, en is grijs zolang hij niets kan doen, zoals **Push** voordat er iets te pushen is.

| Knop | Wat hij doet |
|---|---|
| **Nieuw bestand** | Eerst op elke werkbalk: een nieuw formulierbestand, een nieuw bestand met categorieën of constanten, een playbook, een variabelenbestand. In Inventarissen is het **Nieuwe inventaris**, in Workflows **Nieuwe workflow**, in Uitvoeringsomgevingen **Nieuwe uitvoeringsomgeving** |
| **Importeren** | Haalt inhoud binnen uit een bestand van je computer, zie [Importeren](#import) |
| **Valideren** | Controleert wat open is. In Formulieren, Categorieën en Constanten de hele configuratie, zoals voorheen; in elk YAML-bestand (playbooks, variabelenbestanden, inventarissen, workflows, uitvoeringsomgevingen) zijn YAML: `The YAML is valid.`, of waarom niet |
| **Opslaan** | Schrijft de wijzigingen weg; **Opslaan (lokaal)** in een sectie met een repository |
| **Push** | Commit en pusht de repository, oranje zolang opgeslagen wijzigingen erop wachten. Inhoud die nog in geen repository staat, vraagt waar ze heen moet, zie [Lokale inhoud pushen](../repositories/designer.html#pushing-local-content) |
| **Herstellen** | Zet een eerdere versie terug, zie [Eerdere versie terugzetten](#restore-an-earlier-version) |
| **Bouwen** | Bij de Uitvoeringsomgevingen: bouwt de geopende op een [builder](../rte/designer.html#build-it-in-the-designer), oranje zolang ze sinds haar laatste geslaagde build is gewijzigd |
| **Toevoegen** | Op het tabblad Visueel: een veld, een categorie, een constante, of een variabele van het geopende variabelenbestand. De Categorieën en Constanten hebben dit ook op het tabblad YAML, met **Bewerken** voor allemaal in een dialoogvenster |
| **Opnieuw laden** | Eén in elke sectie. Formulieren, Categorieën en Constanten pullen eerst hun repositories als die er zijn (**Laden (repository)**), anders worden ze opnieuw gelezen; de andere secties lezen hun bestanden opnieuw |
| **Wijzigingen sinds laatste opslag** | Wat de bewerkingen wijzigen, regel voor regel |
| **YAML downloaden** | De geopende YAML, als bestand |
| **Terugzetten** | Terug naar het bestand zoals het het laatst is opgeslagen |

Het tabblad YAML voegt in elke sectie de knoppen van de teksteditor toe: ongedaan maken, opnieuw, knippen, kopiëren, plakken, opmaken, en zoeken en vervangen. Bij de Uitvoeringsomgevingen voegt het ook knoppen toe die de architectuur, de versies, de collections, de packages, de registry en de ondertekeningssleutel instellen.

De Formulieren voegen knoppen toe voor het geopende formulier. Voor een subformulier werken alleen de instellingen, de veldeigenschappen en de constanten:

| Knop | Wat hij doet |
|---|---|
| **Formulierinstellingen**, **Veldeigenschappen** | Openen het tabblad **Visueel** |
| **Pictogram kiezen**, **Achtergrond kiezen**, **Formulierafbeelding** | Het uiterlijk van zijn tegel op de pagina Formulieren |
| **Categorieën toewijzen**, **Rollen toewijzen** | Waar het wordt vermeld, en wie het mag gebruiken |
| **Constante invoegen** | Zet de verwijzing naar een constante bij de cursor |

---

## Importeren

Vanaf 7.9.0 heeft elke sectie een **Importeren**, grijs zolang de sectie niet kan schrijven.

| Sectie | Wat ze importeert |
|---|---|
| **Formulieren** | De formulieren van een YAML-bestand, aangevinkt in een lijst, in het gekozen formulierenbestand; een naam die al bezet is, wordt onder een nieuwe geïmporteerd |
| **Categorieën**, **Constanten**, **Uitvoeringsomgevingen** | De items van een YAML-bestand, aangevinkt in een lijst. De categorieën en constanten gaan in het geopende bestand, een uitvoeringsomgeving wordt als nieuwe opgeslagen; een naam die er al is, krijgt de markering **bestaat al** en wordt overgeslagen |
| **Playbooks**, **Variabelenbestanden**, **Workflows** | Eén bestand van je computer als nieuw bestand, op het pad dat je opgeeft, gecontroleerd terwijl je typt. Een variabelenbestand of een workflowbestand moet YAML zijn |
| **Inventarissen** | Een YAML- of INI-bestand als nieuwe [lokale inventaris](#local-inventories): zijn `inventory.yaml` of `inventory.ini`, onder de naam die je opgeeft, gecontroleerd zoals **Nieuwe inventaris** het controleert |

---

## Eerdere versie terugzetten

Vanaf 7.9.0 kan elke sectie een eerdere versie terugzetten van wat open is.

| Sectie | De getoonde versies |
|---|---|
| **Playbooks**, **Variabelenbestanden**, **Inventarissen**, **Workflows** | Een bestand in een repository: zijn git-geschiedenis, de laatste 30 commits, met hernoemingen gevolgd. Een lokaal bestand: een snapshot van elke opslag, de tekst die de opslag verving, de laatste 10 per bestand |
| **Uitvoeringsomgevingen** | De git-geschiedenis van het bestand met de definitie, elke versie met het item van die definitie |
| **Formulieren**, **Categorieën**, **Constanten** | De configuratiebackups, zoals voorheen (alleen zonder formulierenrepository, of met de configuratie in de database) |

De Formulieren, Categorieën en Constanten zetten een hele back-up in één keer terug, met **Een backup maken voor het herstellen** om te bewaren wat er nu staat. In de andere secties toont **Eerdere versie terugzetten** de versies, nieuwste eerst. Een gekozen versie toont hoe ze verschilt van de open tekst, onder **Wat Terugzetten wijzigt**; **Herstellen** zet haar in de editor, niet opgeslagen, dus **Opslaan** bewaart haar en **Terugzetten** verwerpt haar. Een versie van het bestand van een uitvoeringsomgeving zonder haar item toont het hele bestand, en kan niet worden hersteld. De lokale snapshots staan in een verborgen map van [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Lokale inventarissen

Vanaf 7.9.0 maakt **Nieuwe inventaris** de inventaris eerst in de map met lokale inventarissen, dus er is geen repository nodig om er een te beginnen. Het vraagt eerst de naam van de inventaris, gecontroleerd terwijl je typt: letters, cijfers, punten, streepjes en underscores, en nog geen inventaris met die naam. De inventaris is dan een map van [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) met haar `inventory.yaml` en `group_vars/all.yaml`, en een formulier noemt haar met `inventory:` zoals elke andere.

In de verkenner vragen twee knoppen op de rij van een inventaris, **Nieuw groepsvariabelenbestand** en **Nieuw hostvariabelenbestand**, de naam van een groep of een host en maken ze het bestand ervan, `group_vars/<name>.yaml` of `host_vars/<name>.yaml`. Een dynamische inventaris, een YAML-bestand met een `plugin:`, toont geen groepen of hosts: de tabbladen **Visueel** en **Voorbeeld** zeggen welke plugin de hosts leest wanneer het playbook draait, en je bewerkt haar op het tabblad **YAML**.

Haar **Push**, oranje zodra ze is opgeslagen, bewaart haar in git: elke inventarissenrepository is één inventaris, dus ze gaat altijd in een nieuwe repository. **Nieuwe repository** in het dialoogvenster ervan opent het dialoogvenster **Nieuw** van de repositories, met de naam van de inventaris en het gebruik **Inventarissen** aangevinkt; zodra de repository is gekloond, verhuist de inventaris erheen en wordt gepusht. Dit vraagt `allowInventoryDesign` en toegang tot **Instellingen > Verbindingen > Repositories**.

---

## Beperkte ontwerpers

Vanaf 7.5.0 beperken drie rolinstellingen welke formulieren, playbooks en workflows de designer toont, zodat elk team zijn eigen ontwerpt. Alle drie staan standaard aan en altijd aan voor admins:

| Optie | Uitgeschakeld toont de designer alleen |
|---|---|
| `designAllForms` (**Alle formulieren bewerken**) | De formulieren waarvan de `roles` een van de rollen van de gebruiker bevatten, en de subformulieren die geen verborgen formulier gebruikt |
| `designAllPlaybooks` (**Alle playbooks bewerken**) | De playbooks die de formulieren van de gebruiker uitvoeren, en die nog geen formulier gebruikt |
| `designAllWorkflows` (**Alle workflows bewerken**) | De workflowbestanden die de formulieren van de gebruiker uitvoeren, geneste inbegrepen, en die nog geen formulier gebruikt |

Een formulier voert een playbook uit via zijn `playbook`, zijn ansible-stappen en de workflows die het uitvoert, geteld met de repository die het noemt (`playbookRepository`, sinds 7.8.0, waarbij `__self__` die is waarin het formulier staat): `playbooks/site.yml` van de ene repository is niet `site.yml` van een andere. Zie [Een repository in de eigen indeling van Ansible](../repositories/ansible-layout.html). Wat een beperkte ontwerper niet kan:

- **Een verborgen bestand zien.** Het wordt nooit getoond of genoemd: wie er een opent, krijgt het antwoord van een ontbrekend bestand, en een nieuw bestand met zijn naam dat van een bestand dat er al is.
- **Ernaar verwijzen.** Een formulier dat een verborgen formulier als subformulier noemt, toont er niets van, en een formulier of workflowbestand dat een verborgen playbook of workflow noemt, wordt geweigerd.
- **Een gedeeld subformulier wijzigen.** Een subformulier dat ook een verborgen formulier gebruikt, is alleen-lezen, en een opgeslagen formulier moet een van de rollen van de gebruiker houden.
- **De verborgen formulieren van een bestand aanraken.** Een bestand met meerdere formulieren houdt de verborgen formulieren bij het opslaan zoals ze zijn, en het terugzetten van een back-up van de formulieren wordt geweigerd.
- **Code toevoegen die de server uitvoert.** Een opgeslagen formulier mag er geen expressie of query bij krijgen die de server uitvoert, en de voorvertoning van een nog niet opgeslagen formulier voert geen eigen expressie uit.
- **Bestandsnamen lezen in de uitvoer van git.** De uitvoer van een pull of een push laat de regels weg die bestanden noemen.

`allowFormDesign`, `allowPlaybookDesign` en `allowWorkflowDesign` bepalen nog steeds of de getoonde bestanden gewijzigd kunnen worden. Inventarissen, variabelenbestanden, categorieën en constanten blijven zichtbaar voor elke ontwerper. Een gebruiker met maar een deel van de instellingen ziet op de tabbladen **Formulieren** van de instellingenpagina's en op het tabblad **Gebruikt door** van een referentie alleen zijn eigen formulieren en workflowbestanden.
