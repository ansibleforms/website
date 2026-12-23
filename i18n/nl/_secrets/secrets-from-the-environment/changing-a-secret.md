---
layout: default
title: "Een geheim wijzigen"
parent: "Geheimen uit de omgeving"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Een geheim wijzigen
{: .no_toc }

Geef de server een nieuwe waarde, en laat hem die gebruiken
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de server leest zijn omgeving alleen bij het starten, dus een nieuwe waarde vraagt een herstart.

---

## De stappen

Bij een git-repository hoort na de herstart ook een pull:

1. Wijzig de waarde waar ze wordt bewaard: de geheimenbeheerder, het `Secret` of het bestand.
2. [Herstart de server](#restarting-the-server).
3. De config seed wordt bij de start toegepast. Gebruik voor een git-repository **Pull** op de repository, of wacht op de volgende pull.

---

## De server herstarten

Hoe je herstart, hangt af van waar de server draait:

| Waar | Commando |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker of Podman | Verwijder de container en draai hem opnieuw: alleen herstarten behoudt de oude variabelen |
| Native installatie | `sudo systemctl restart ansibleforms` |

Een `Secret` dat wijzigt, herstart de pods niet die het als variabelen lezen, wie het ook wijzigde. Herstart bij meerdere app-nodes ze allemaal.
