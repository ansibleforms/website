---
layout: default
title: "De rollen in de app bewerken"
parent: "Rollen"
nav_order: 5
translated_from: ea5195e8d27a358197018b067109d82e927fea72
---

# De rollen in de app bewerken
{: .no_toc }

De pagina Rollen, de wizard ervan, en wie ze mag wijzigen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: rollen toevoegen en wijzigen zonder een bestand aan te raken.

De rollen worden bewerkt onder **Instellingen > Toegang > Rollen**, en opslaan schrijft ze terug waar ze vandaan worden gelezen.

---

## Een rol toevoegen

**Rol toevoegen** opent de wizard **Nieuwe rol**, sinds 7.8.0 in vier stappen:

| Stap | Wat ze vraagt |
|---|---|
| **Details** | De naam, uniek onder de rollen, en de beschrijving. **Volgende** wacht op een naam die geen andere rol heeft |
| **Rechten** | De [rolinstellingen](../role-options.html), in hun vijf groepen, met de standaardwaarden van iedereen als begin |
| **Gebruikers** | De gebruikers die de rol noemt, elk gekozen met **Gebruiker toevoegen** |
| **Groepen** | De groepen die de rol noemt, elk gekozen met **Groep toevoegen** |

**Opslaan**, op de laatste stap, voegt de rol toe en slaat de rollen op; als het opslaan wordt geweigerd, blijft de wizard open en wordt er niets toegevoegd. Een rij van de lijst opent de pagina van de rol, met de tabbladen **Details** (naam, beschrijving en rechten), **Gebruikers**, **Groepen** en **Formulieren**. **Details** wordt vastgelegd met **Opslaan**; een gebruiker of groep toevoegen of verwijderen wordt meteen opgeslagen. **Rol toevoegen** is uitgeschakeld zolang de rollen niet vanaf de pagina kunnen worden opgeslagen, bijvoorbeeld als ze uit een ytt-template komen.

---

## Wie ze mag wijzigen

Een gebruiker met de rolinstelling `showSettings` wijzigt de rollen; met alleen `showAccessSettings`, vanaf 7.13.0, zijn ze alleen-lezen. Alleen een beheerder wijzigt wie beheerder is, via de rol `admin` of een rol met de instelling `admin`, of neemt de beheerders een instelling af. Geen enkele opslag mag de beheerder die opslaat zijn beheerdersrechten, de aanmelding (`allowLogin`) of de instellingen (`showSettings`) afnemen. Opslaan wordt geweigerd zolang iemand het [designer-slot](../../designer/lock.html) heeft.

---

## Met een repository

Met een repository voor de rollen schrijft opslaan alleen de rollen die het wijzigde, elk in zijn eigen bestand, met behoud van de commentaren en de andere items, en de wijziging wacht op de **Push** van de repository. Het wordt geweigerd zolang de repository niet gekloond is, zolang haar rollen een ytt-template zijn, of zolang git een rol bevat die de app weigert: herstel die eerst in git.
