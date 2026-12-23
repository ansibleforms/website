---
layout: default
title: "Begrippen"
nav_order: 3
translated_from: 47a680671c91cc1711e72bcf90416e2d6573f5e9
---

# Begrippen
{: .no_toc }

De termen die in deze documentatie worden gebruikt, elk gelinkt aan de eigen pagina
{: .fs-6 .fw-300 }

---

## Woordenlijst

De begrippen in alfabetische volgorde:

| Term | Betekenis |
|---|---|
| **[AnsibleForms-runner](rte/runner/)** | De runner die de playbooks en de workflows draait, van het type **AnsibleForms** in de app; hij draait elke job in een eigen container of pod |
| **[Goedkeuringspunt](forms/approval.html)** | Een pauze in een job totdat genoeg van zijn goedkeurders hem goedkeuren, of een van hen hem afwijst |
| **[Builder](rte/builder.html)** | Een service die de uitvoeringsomgevingen bouwt die in de Designer zijn gedefinieerd, en hun images naar een registry pusht; hij draait geen jobs |
| **[Categorie](repositories/categories.html)** | Een groep in de boom met formulieren op de pagina Formulieren, bewaard onder `controller_categories:` |
| **[Config seed](seed/)** | Een YAML-bestand (`CONFIG_SEED_PATH`) dat de beheerobjecten declareert, zoals runners en referenties |
| **[Configuratie in git](repositories/config-as-code.html)** | Configuratie als code: de instellingen, de toegang en de verbindingen, bewaard in een git-repository, in beide richtingen gelezen en geschreven |
| **[Constante](repositories/constants.html)** | Een waarde die elk formulier in een placeholder kan noemen, `$(NAME)`, bewaard onder `controller_constants:` |
| **[Controller](how-it-works.html#architecture)** | De AnsibleForms-server: de webinterface, de API en de database erachter; hij geeft elke job aan een runner en draait zelf geen playbook |
| **[Referentie](credentials.html)** | Een opgeslagen login, versleuteld met `ENCRYPTION_SECRET`: een gebruiker en wachtwoord (en host, poort, database), of sinds 7.3.0 het adres en de geheimen van een service, zoals een LDAP-directory, een SSO-provider, een runner of een HashiCorp Vault |
| **[Designer](designer/)** | De browsereditor voor categorieën, constanten, formulieren, playbooks, inventarissen, variabelenbestanden, workflows en uitvoeringsomgevingen, die door één persoon tegelijk wordt gebruikt |
| **[Uitvoeringsomgeving](runtime-environments.html)** | Kortweg EE: het image waarin een job draait, met python, ansible-core en de collections (`ansibleforms-rte-full` of een eigen image) |
| **[Expressie](expressions/)** | JavaScript dat een veldwaarde berekent, in de browser (`runLocal: true`) of op de server |
| **[Extravars](formfields/)** | De variabelen die naar het playbook of de template worden gestuurd, opgebouwd uit de veldwaarden |
| **[Formulier](forms/)** | Een YAML-definitie die invoer verzamelt en een playbook, een template of een workflow uitvoert |
| **[Formulierveld](formfields/)** | Eén invoer van een formulier, zoals `text`, `enum` of `checkbox`; de waarde ervan wordt een extravar |
| **[Job](jobs/)** | Eén run van een formulier, met zijn status, extravars en uitvoer, bewaard in de jobgeschiedenis |
| **[Jointoken](runners/list.html#join-tokens)** | Een token (`afj_...`) dat een nieuwe runner of builder meteen goedkeurt, zonder op een admin te wachten |
| **[Launch-validatie](launch-validation/)** | De eigen controle van een start door de server, op de regels en de extravars ervan, wie hem ook stuurt |
| **[Node-runner](rte/run.html)** | De eerste AnsibleForms-runner, de server gestart met `AF_ROLE=rte`, die elk playbook in zijn eigen container draait; verouderd, verwijderd in 8.0 |
| **[Meldingskanaal](notification-channels.html)** | Een mailserver, een Slack- of Teams-kanaal, een Telegram-chat of een webhook waar meldingen en goedkeuringsverzoeken naartoe gaan |
| **[Persistente map](customization/paths.html)** | De map met de bestanden die AnsibleForms moet bewaren over herstarts en upgrades heen |
| **[Placeholder](expressions/placeholders.html)** | Een verwijzing geschreven als `$(name)`, vervangen door de waarde van een ander veld, een constante of de huidige gebruiker |
| **[Registry](registries.html)** | De containerregistry waar de images van de uitvoeringsomgevingen heen gepusht en vandaan gepulld worden |
| **[Repository](repositories/)** | Een git-remote die AnsibleForms kloont en bijhoudt, voor de formulieren, de playbooks of de instellingen die haar gebruikstypen noemen |
| **[Rol](repositories/roles.html)** | Een set gebruikers en groepen; een formulier noemt de rollen die het mogen zien en uitvoeren, `default` voor iedereen |
| **[Rolinstelling](repositories/role-options.html)** | Een schakelaar van een rol die zijn leden een functie toestaat, zoals `showDesigner` of `allowJobRelaunch` |
| **[Runner](runners.html)** | Waar een job draait, toegevoegd onder **Verbindingen > Runners**: een AnsibleForms-runner voor playbooks, of AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins voor templates en jobs. Een formulier kiest er een met `runner:`, of draait op de standaardrunner van zijn type |
| **[Planning](jobs/schedules.html)** | Een formulier dat is ingesteld om later te draaien, één keer op een gekozen tijdstip of telkens opnieuw |
| **[Secret store](secret-stores/)** | Een verbinding met HashiCorp Vault of CyberArk die de gebruiker en het wachtwoord van een referentie levert |
| **[Subformulier](forms/subform.html)** | Een herbruikbare set velden die de rijen van een veld `list` of het object van een veld `yaml` beschrijft |
| **[Worker](production/scaling.html#roles)** | Het achtergrondwerk van de controller, zoals de planningen, de back-ups en de synchronisatie van repositories; een eigen proces als er meerdere controller-nodes zijn |
| **[Workflow](workflows/)** | Een graaf van playbooks, goedkeuringen en andere workflows, gekoppeld bij succes, bij fout of altijd, in de syntaxis van AWX |
{: .terms }
