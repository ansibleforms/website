---
layout: default
title: "Een aanmelding blokkeren"
parent: "Gebruikers en groepen"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Een aanmelding blokkeren
{: .no_toc }

Een gebruiker buiten houden zonder iets te verwijderen
{: .fs-6 .fw-300 }

---

Voor beheerders: beëindig de sessies van een gebruiker en weiger zijn volgende aanmelding.

De schakelaar **Aanmelden toestaan** op de pagina van een gebruiker blokkeert de gebruiker, lokaal of uit een directory, zonder iets te verwijderen.

Zet je hem uit en sla je dat na een bevestiging op met **Opslaan**, dan eindigen de sessies en API-tokens van de gebruiker meteen en wordt elke aanmelding geweigerd totdat je hem weer aanzet. De gebruikerslijst heeft daarvoor **Aanmelden blokkeren** en **Aanmelden toestaan** in het menu van elke rij, zonder op te slaan. Een token van een provider voor [JWT-authenticatie](../authentication/jwt.html) wordt binnen 30 seconden geweigerd.

Je kunt de gebruiker `admin` niet blokkeren, en ook je eigen aanmelding niet.
