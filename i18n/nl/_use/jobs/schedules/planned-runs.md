---
layout: default
title: "Geplande uitvoeringen"
parent: "Planningen"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Geplande uitvoeringen
{: .no_toc }

Wat Later uitvoeren doet: één run van een formulier, als de gebruiker die hem plande
{: .fs-6 .fw-300 }

---

Voor beheerders: de uitvoeringen die gebruikers voor zichzelf plannen, en hoe die worden gecontroleerd.

**Later uitvoeren (eenmalig)** maakt een geplande uitvoering: een eenmalige planning die hoort bij de gebruiker die ervoor koos. Vanaf 7.2.0 geldt dit voor elke gebruiker, ook voor een admin of iemand met `allowScheduledJobs`.

- **Bij het plannen** controleert de server of de gebruiker het formulier mag uitvoeren (de `roles` ervan), en verbose-modus vereist `allowVerboseMode`. Een geplande uitvoering is altijd eenmalig; een cron-expressie of een rrule wordt geweigerd. Vanaf 7.13.0 vereist [check-modus](../actions.html#check-mode) `allowCheckMode`.
- **Onder launch-validatie `enforce`** worden de veldwaarden bij het plannen gecontroleerd, zodat een uitvoering die geweigerd zou worden, wordt geweigerd terwijl de gebruiker er nog naar kijkt.
- **Wanneer ze draait**, draait de job als die gebruiker, met die gebruiker als eigenaar, met dezelfde controles als een start vanuit de browser: de rollen van het formulier zoals ze dan zijn, de gereserveerde extravars verwijderd, en launch-validatie. `ansibleforms_user` beschrijft die gebruiker.

Wie plant zonder `allowScheduledJobs`, ziet **Jobs > Gepland** niet; de job verschijnt in zijn eigen jobgeschiedenis. Een geplande uitvoering wordt altijd na haar run verwijderd.
