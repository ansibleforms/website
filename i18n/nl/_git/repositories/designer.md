---
layout: default
title: "Designer en push"
parent: "Git-repositories"
nav_order: 4
translated_from: 28b6311b981eaca9e46e8e4fc93ada3bb2d7a08a
---

# Designer en push
{: .no_toc }

Formulieren bewerken in de designer en ze naar de repository pushen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Bewerken en pushen vanuit de designer

Met een repository die voor formulieren wordt gebruikt, bewerkt de designer de bestanden in haar working tree en pusht hij ze terug naar de remote.

| Knop | Wat hij doet |
|---|---|
| **Opslaan (lokaal)** | Schrijft de formulieren, de categorieën en de constanten naar de working trees, zonder te committen |
| **Opslaan (repository)** | Commit en pusht de opgeslagen wijzigingen; beschikbaar zodra er wijzigingen zijn die nog niet zijn gepusht |
| **Laden (repository)** | Pullt de formulierenrepositories en laadt de designer opnieuw, na een bevestiging als er niet-opgeslagen wijzigingen zijn |

Formulieren blijven in hun repository; nieuwe wachten, al bruikbaar, in [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) tot je pusht. Een formulier dat in een submap is opgeslagen, houdt zijn relatieve pad: `team/deploy.yaml` wordt gepusht naar `team/deploy.yaml` onder de formulierenmap van de repository. Een nieuw formulier waarvan het pad daar al bestaat, wordt niet overschreven; het blijft in staging, dus geef het een andere naam. Met meerdere formulierenrepositories vragen **Opslaan (repository)** en **Laden (repository)** welke, met als standaard die met het gecombineerde configuratiebestand van vroeger, anders de eerste; vanaf 7.9.0 vraagt de push het in het dialoogvenster van [Lokale inhoud pushen](#pushing-local-content), met **Alles pushen** naast **Push**.

Een push doorloopt deze stappen, zowel vanuit de designer als met **Push** op de pagina Repositories:

1. Hij staget alle wijzigingen, of alleen die van de [map](adding.html#one-folder-as-the-root) van de repository als die er een leest.
2. Hij commit ze als `AnsibleForms`, met een bericht dat zegt wat er is gepusht en door wie.
3. Hij fetcht, rebaset op de remote en pusht, en probeert het tot vijf keer opnieuw.
4. De instellingen en verbindingen die de rebase uit de remote meebracht, worden in de app ingelezen, zoals na een pull.

| Gepusht vanuit | Commitbericht |
|---|---|
| De formulieren, of de eigen **Push** van een **Formulieren**-repository | `Forms sync by <user>` |
| Een andere sectie van de designer | `Playbooks sync by <user>`, en hetzelfde met `Vars files`, `Inventories`, `Workflows` of `Execution environments` |
| Een repository die alleen instellingen en verbindingen bevat | De typen die ze bevat, zoals `Credentials, runners sync by <user>` |

Een rebaseconflict wordt afgebroken en de bestanden met conflicten worden opgesomd; herstel ze in de remote, of gebruik **Resetten** op de pagina Repositories.

Wordt één enkele formulierenrepository leeg gekloond, dan kopieert AnsibleForms de basisconfiguratie en de formulieren naar haar working tree, zodat een push (**Opslaan (repository)**, of **Push** op de pagina Repositories) ze publiceert. Meer over de designer staat in [Designer en git](../gui/designer-and-git.html).

---

## Lokale inhoud pushen

Vanaf 7.9.0 heeft inhoud die nog in geen repository staat ook een **Push**, die vraagt waar ze heen gaat, in elke sectie met hetzelfde dialoogvenster. Lokale inhoud is een formulier in lokale modus (geen formulierenrepository), de categorieën of de constanten die geen repository bevat, een playbook, variabelenbestand of workflowbestand van de lokale mappen, en een [lokale inventaris](../designer/#local-inventories). Eenmaal opgeslagen wordt haar **Push**, met de titel **Naar een repository pushen**, oranje. Het opent één dialoogvenster: de repositories van de sectie in een dropdownmenu, en **Nieuwe repository** op een eigen regel eronder, dat het dialoogvenster **Nieuw** van de repositories opent met het gebruik van de sectie aangevinkt en de nieuwe kiest zodra ze is gekloond. **Pushen** verplaatst de inhoud dan naar de gekozen repository en pusht haar:

| Sectie | Wat Push doet |
|---|---|
| **Formulieren** | Een nieuwe formulierenrepository neemt de lokale formulieren over bij haar eerste kloon; de formulierenrepository wordt daarna gecommit en gepusht |
| **Categorieën**, **Constanten** | Hun lokale bestanden verhuizen naar de repository, in dezelfde bestanden, en daarna wordt gepusht |
| **Playbooks**, **Variabelenbestanden** | Elk lokaal bestand verhuist naar hetzelfde pad in de repository, en daarna wordt gepusht |
| **Workflows** | Het geopende bestand verhuist naar hetzelfde pad in de repository, en daarna wordt gepusht |
| **Inventarissen** | Alleen een nieuwe repository: elke inventarissenrepository is één inventaris. Ze is naar de inventaris genoemd, die erheen verhuist zodra ze is gekloond, en wordt meteen gepusht |

Een bestand houdt zijn pad in de repository. Heeft de repository al een bestand op een pad dat wordt verplaatst, dan wordt de verplaatsing geweigerd en verhuist er niets.

**Nieuwe repository** vraagt toegang tot **Instellingen > Verbindingen > Repositories**; zonder die toegang biedt het dropdownmenu de bestaande repositories, en als er geen zijn, zegt het dialoogvenster `No repository yet: an admin adds one in Settings > Repositories.` Inhoud die al in een repository staat, houdt haar **Push** met één klik, die niets vraagt.
