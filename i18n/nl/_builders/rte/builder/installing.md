---
layout: default
title: "Installeren en aansluiten"
parent: "AnsibleForms-builder"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# Installeren en aansluiten
{: .no_toc }

Drie manieren om een builder te installeren, en drie manieren om hem toe te laten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: zet een builder op een host, en verbind hem met de controller.

---

## Installeren

Een builder maakt verbinding met de controller en met de registries waarnaar hij pusht; niets hoeft hem te bereiken. Installeer hem op een van drie manieren:

| Hoe | Waar het beschreven staat |
|---|---|
| Het installatieprogramma | [Een builder](../../installation/installer.html#a-builder): `--role builder`, op Docker, Podman, Kubernetes of direct op de server, met BuildKit als root-service |
| De Helm-chart | [Een builder op Kubernetes](../../installation/kubernetes.html#a-builder-on-kubernetes): de buildermodus van de chart, `builder.enabled` |
| Met de hand | [Docker](docker.html#docker), [Docker Compose](docker.html#docker-compose) of [Podman](docker.html#podman) |

Het installatieprogramma en de chart geven de builder een eigen token en laten hem vragen om aan te sluiten, of laten hem meteen aansluiten met een jointoken: zie [Aansluiten bij de controller](#joining-the-controller).

---

## Aansluiten bij de controller

De controller laat een builder op een van drie manieren toe, zoals hij een [runner](../../runners/list.html#asking-to-join) toelaat.

| Manier | Hoe |
|---|---|
| Eerst toegevoegd | Open **Instellingen > Verbindingen > Builders** en klik op **Builder toevoegen**: geef hem een naam en een AnsibleForms-referentie (**Referentie toevoegen** onder de lijst maakt er een, met een token van minstens 16 tekens). Start de builder met die naam als `RTE_NAME` en het token van de referentie als `RTE_TOKEN`: hij maakt meteen verbinding |
| Goedgekeurd door een admin | Gestart met een naam en een eigen token vraagt de builder om aan te sluiten en wacht. Een admin keurt hem goed in de melding boven de lijst onder **Builders**, na te controleren dat de getoonde vingerafdruk die is die het installatieprogramma toonde |
| Met een jointoken | Een [jointoken](../../runners/list.html#join-tokens), gemaakt met `POST /api/v2/runner/jointoken` (`maxUses: 1` voor één builder), meegegeven als `RTE_JOIN_TOKEN`: het keurt de builder de eerste keer goed. Daarna meldt hij zich aan met zijn eigen `RTE_TOKEN` |

Vanaf 7.12.0 tellen de builders die op goedkeuring wachten ook mee in de [bel](../../notifications/in-the-app.html#the-bell) in de kopbalk, voor de gebruikers die ze kunnen zien. Alleen een admin kan een builder toevoegen, goedkeuren en verwijderen.

Eenmaal goedgekeurd meldt de builder zich aan met zijn eigen `RTE_TOKEN`, dat de controller in zijn referentie bewaart: bewaar dat token bij de builder.
