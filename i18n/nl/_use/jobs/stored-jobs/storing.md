---
layout: default
title: "Opslaan en laden"
parent: "Opgeslagen jobs"
nav_order: 1
translated_from: d36d758e375f574b555b98f93461278715017aad
---

# Opslaan en laden
{: .no_toc }

Sla de waarden van een formulier op, en vul het er later weer mee in
{: .fs-6 .fw-300 }

---

Voor iedereen van wie de rol `allowStoredJobs` heeft: sla de waarden van een formulier op, en laad ze.

Opgeslagen jobs bewaren de waarden van een formulier, zodat je ze opnieuw kunt laden in plaats van elke keer dezelfde velden in te vullen.

Om op te slaan vul je het formulier in, open je de keuzelijst naast **Verzenden** en kies je **Store**. Vul in het paneel dat opent, met als titel **Opslaan** en de naam van het formulier, een **Naam** en een optionele **Beschrijving** in, kies bij **Verwijderd** wanneer hij verwijderd wordt (zie [Wanneer hij verwijderd wordt](removal.html)), en klik op **Opslaan**. Wachtwoord- en constante velden worden nooit opgeslagen. Het dialoogvenster van een subformulier, zoals een rij van een lijst, heeft een eigen **Laden uit opslag** en **Opslaan in opslag**, en bewaart onvoltooide waarden zonder ze te valideren.

Om te laden kies je **Laden uit opslag** bovenaan het formulier. Het paneel toont je opgeslagen jobs voor dat formulier, met hun aanmaak- en vervaldatum; kies er een om het formulier met de waarden ervan te vullen. Er draait niets tot je verzendt.

Vanaf 7.5.0 kan een opgeslagen job worden gedeeld. Hij blijft van jou: de anderen kunnen hem laden, en alleen jij, of een gebruiker met `showSettings`, kan hem wijzigen of verwijderen. Beide kanten hebben een rolinstelling nodig:

| Rolinstelling | Wat ze toestaat |
|---|---|
| `allowStoredJobsShare` | **Delen met andere gebruikers** aanzetten bij het opslaan, of op de pagina van de opgeslagen job |
| `allowStoredJobsViewAll` | De gedeelde van andere gebruikers zien onder **Laden uit opslag**, elk met de naam van zijn eigenaar |

Standaard hebben alleen admins ze. De anderen zien een opgeslagen job alleen als hij hoort bij een formulier dat ze mogen openen, zonder zijn wachtwoordwaarden, en een formulier met `allowStoredJobSharing: false` schakelt het delen voor zijn opgeslagen jobs uit.

Vanaf 7.14.0 bewaart een opgeslagen job geen wachtwoord meer, op welk niveau ook: die welke zijn getypt in de rijen van een lijst, in een YAML-subformulier of in het dialoogvenster van een subformulier, en die tot en met 7.13 werden opgeslagen, worden ook weggelaten. Oudere opgeslagen jobs worden bij de eerste start na de upgrade opgeschoond. Een waarvan het formulier niet kan worden geladen, wordt zonder waarden getoond, in het log genoemd en elke dag en bij elke start opnieuw geprobeerd. [Back-ups](../../production/backups.html) van daarvoor, ook die van vlak vóór de upgrade, bevatten de oude waarden nog.

Opgeslagen jobs worden bewaard in de database van AnsibleForms (tabel `stored_jobs`), met de naam van het formulier, je gebruiker als `<type>/<username>` (bijvoorbeeld `local/admin`) en de waarden als JSON. Een naam moet uniek zijn per gebruiker en formulier; een tweede met dezelfde naam opslaan mislukt met "Er bestaat al een opgeslagen formulier met deze naam."
