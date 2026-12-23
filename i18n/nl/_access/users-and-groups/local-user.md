---
layout: default
title: "Lokale gebruikers"
parent: "Gebruikers en groepen"
nav_order: 1
redirect_from:
  - /users-and-groups/several-groups.html
translated_from: 31fa39f025b29f151d306796cc7c86582222942f
---

# Lokale gebruikers
{: .no_toc }

Een gebruiker toevoegen, zijn pagina en zijn groepen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de gebruikers die zich aanmelden met een wachtwoord dat in AnsibleForms wordt bewaard.

---

## Een gebruiker toevoegen

**Gebruiker toevoegen** opent de wizard **Nieuwe gebruiker** in vier stappen:

| Stap | Wat ze vraagt |
|---|---|
| **Gebruiker** | De gebruikersnaam, de beschrijving en het e-mailadres; alleen de gebruikersnaam is verplicht |
| **Wachtwoord** | Het wachtwoord, twee keer getypt: **Volgende** wacht tot beide gelijk zijn. Zie de [regels voor een wachtwoord](../security/hardening.html#sign-in-limits-and-passwords) |
| **Groep** | De lokale groep waartoe de gebruiker behoort, en die hem de rollen van de groep geeft |
| **Rollen** | De rollen die de gebruiker zelf krijgt, elk gekozen met **Rol toevoegen**; er is er geen nodig |

De stap **Rollen** en het twee keer getypte wachtwoord zijn nieuw in 7.8.0. **Opslaan**, op de laatste stap, maakt de gebruiker aan en geeft hem daarna de gekozen rollen: een rol die hij niet kon krijgen, wordt in een melding genoemd, en de gebruiker wordt toch aangemaakt.

---

## De pagina van een gebruiker

De pagina van een gebruiker, `/settings/users/<id>`, heeft deze tabbladen:

| Tabblad | Wat het toont |
|---|---|
| **Details** | De schakelaar **Aanmelden toestaan**, de gebruikersnaam, de beschrijving, het e-mailadres en, vanaf 7.3.0, **Laatst aangemeld** |
| **Groepen** | De groepen waartoe de gebruiker behoort |
| **Rollen** | De rollen die de gebruiker heeft, en waar elke rol vandaan komt: **Direct**, **Via** een groep, of **Iedereen**. **Rol toevoegen** geeft de gebruiker zelf een rol, **Uit rol verwijderen** neemt die weer af |
| **Formulieren** | De formulieren die die rollen openen |
| **Jobs** | De jobs die de gebruiker heeft gestart, de nieuwste eerst |
| **Opgeslagen invoer** | De formulierwaarden die de gebruiker heeft opgeslagen om opnieuw uit te voeren |
| **Planners** | De jobs die de gebruiker met Later uitvoeren heeft gepland |
| **Activiteit** | Wat het auditlogboek de gebruiker heeft zien doen |
| **API-tokens** | De API-tokens van de gebruiker, met wanneer elk is aangemaakt, verloopt en voor het laatst is gebruikt; **Intrekken** beëindigt er een meteen |

Vanaf 7.3.0 worden de aanmeldingen van een lokale gebruiker vastgelegd, zoals dat bij een LDAP- of SSO-gebruiker al gebeurde: **Laatst aangemeld** toont de laatste, en de gebruikerslijst heeft voor elke bron een sorteerbare kolom **Laatst aangemeld**, zodat een account dat niemand gebruikt opvalt. Een geweigerde aanmelding wordt niet vastgelegd, en een lokale gebruiker die zich sinds de upgrade niet heeft aangemeld, toont `–`.

**Wachtwoord wijzigen** en **Verwijderen** staan rechtsboven. Wat je wijzigt onder **Details**, ook de schakelaar **Aanmelden toestaan**, wordt vastgelegd met **Opslaan**. De gebruikersnaam blijft die waarmee de gebruiker is gemaakt, en de gebruiker `admin` kan nooit worden verwijderd.

---

## Meerdere groepen

Een lokale gebruiker kan tot meerdere groepen behoren, en krijgt de rollen van elk daarvan: rollen noemen een groep `local/<group>`.

Op het tabblad **Groepen** voegt **Groep toevoegen** de gebruiker aan een andere groep toe, en het menu van een rij of de selectievakjes verwijderen er een. Een gebruiker houdt minstens één groep. De gebruikerslijst heeft daarvoor **Aan groep toevoegen** in het menu van elke rij.
