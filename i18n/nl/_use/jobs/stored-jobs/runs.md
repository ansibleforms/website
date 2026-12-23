---
layout: default
title: "Laatste gebruik en uitvoeringen"
parent: "Opgeslagen jobs"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Laatste gebruik en uitvoeringen
{: .no_toc }

Wanneer een opgeslagen job voor het laatst is gebruikt, en de jobs die ermee zijn gestart
{: .fs-6 .fw-300 }

---

Voor wie de lijst opgeruimd houdt: welke opgeslagen jobs nog in gebruik zijn.

Vanaf 7.7.0 onthoudt een opgeslagen job zijn laatste gebruik en de ermee gestarte jobs, zodat je ziet welke nog gebruikt worden.

Deze starts tellen als gebruik van een opgeslagen job:

| Start | Wanneer het telt |
|---|---|
| Het formulier dat ermee geopend is (**Openen in formulier**), of gevuld met **Laden uit opslag** | Als de job gestart wordt |
| **Later uitvoeren** vanuit dat formulier | Als de geplande uitvoering afgaat, niet als die gepland wordt |
| Een **herstart** van een job die ermee gestart is | Als de herstart begint, met dezelfde of gewijzigde waarden |
| De MCP-tool `launch_job` of `plan_job` ermee | Zoals hierboven |

De uitvoeringen van een planning tellen nooit, ook niet van een planning die van een opgeslagen job is gemaakt: een planning houdt een eigen kopie van de waarden. Een start telt alleen als de gebruiker de opgeslagen job mag zien; een die intussen verwijderd of verborgen is, wordt overgeslagen en de job draait toch.

De jobpagina noemt de opgeslagen job waarmee een job gestart is, met een link, als je die mag zien. Het tabblad **Uitvoeringen** van de pagina van de opgeslagen job toont de jobs die ermee gestart zijn en die je mag zien, met hun status, start, einde en duur.
