---
layout: default
title: "Versies"
parent: "Disclaimer"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versies
{: .no_toc }

Een versie van de disclaimer toevoegen, inschakelen, wijzigen en verwijderen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: elke versie bewaart één tekst zoals die werd geaccepteerd, zodat je altijd kunt nagaan wat een gebruiker accepteerde.

---

## De lijst met versies

Vanaf 7.3.0 toont **Instellingen > Toegang > Disclaimer** de versies, de nieuwste eerst:

| Kolom | Betekenis |
|---|---|
| **Ingeschakeld** | Of dit de versie is die gebruikers accepteren; er is er hoogstens één ingeschakeld |
| **Versie** | Het nummer, oplopend vanaf 1 |
| **Titel** | De titel van het dialoogvenster |
| **Gepubliceerd door** | Wie haar heeft toegevoegd |
| **Gepubliceerd** | Wanneer |
| **Acceptaties** | Hoeveel gebruikers haar accepteerden |

Een klik op een rij, of **Bewerken** in het rijmenu, opent de [pagina van de versie](#a-versions-page). Het menu heeft ook **Inschakelen** of **Uitschakelen**, en **Verwijderen**.

---

## Een versie toevoegen

**Disclaimer toevoegen** opent een dialoogvenster voor een nieuwe versie, met het volgende nummer, die pas is ingeschakeld als je haar inschakelt:

| Veld | Betekenis |
|---|---|
| **Titel** | De titel van het dialoogvenster, zoals Gebruiksvoorwaarden, hooguit 200 tekens |
| **Tekst** | Waarmee gebruikers akkoord gaan, maximaal 20000 tekens. Platte tekst: regeleinden blijven behouden |
| **Selectievakje** | Wat gebruikers aanvinken voordat ze kunnen accepteren, eerst "Ik heb deze voorwaarden gelezen en ga ermee akkoord.", hooguit 200 tekens |

Alle drie zijn verplicht. De versie die tot dan toe was ingeschakeld, blijft degene die gebruikers accepteren, zodat een nieuwe tekst vooraf kan worden voorbereid.

---

## De pagina van een versie

Vanaf 7.3.0 heeft elke versie een eigen pagina, met twee tabbladen:

| Tabblad | Wat het bevat |
|---|---|
| **Details** | De titel, de tekst, het label van het selectievakje en de schakelaar **Ingeschakeld**, allemaal vastgelegd met **Opslaan** |
| **Acceptaties** | Wie deze versie accepteerde, zie [Acceptaties](acceptances.html) |

**Voorbeeld** toont het dialoogvenster zoals gebruikers het zullen zien, met je wijzigingen voordat ze zijn opgeslagen. Het zoekvak boven de tabbladen doorzoekt beide tegelijk: de velden onder **Details** en de rijen onder **Acceptaties**.

---

## Een versie inschakelen

**Inschakelen** in een rijmenu, of de schakelaar **Ingeschakeld** op de pagina van de versie, maakt die versie degene die gebruikers accepteren en schakelt de andere uit.

Gebruikers die die versie al accepteerden, worden niet opnieuw gevraagd, dus een eerdere versie kan opnieuw worden ingeschakeld zonder iedereen te vragen.

**Uitschakelen** op de ingeschakelde versie zet de disclaimer uit totdat er weer een versie wordt ingeschakeld; de versies en acceptaties blijven bestaan.

---

## De tekst wijzigen

**Opslaan** van een gewijzigde titel, tekst of label van het selectievakje dat gebruikers al accepteerden, vraagt **Iedereen opnieuw vragen?**:

| Antwoord | Wat er gebeurt |
|---|---|
| **Iedereen opnieuw vragen** | De acceptaties van deze versie worden gewist, en elke gebruiker accepteert haar opnieuw |
| **Houden als correctie** | De tekst wordt herschreven, bijvoorbeeld voor een typfout, en de acceptaties blijven gelden: niemand wordt opnieuw gevraagd |

Een versie die nog niemand accepteerde, wordt opgeslagen zonder te vragen.

Beide antwoorden vervangen de tekst waarmee gebruikers akkoord gingen. Wil je die bewaren, en wie hem accepteerde, [voeg dan een nieuwe versie toe](#adding-a-version) en schakel die in.

---

## Een versie verwijderen

**Verwijderen**, in het rijmenu of op de pagina van de versie, verwijdert de versie **en de registratie van wie haar accepteerde**. De ingeschakelde versie verwijderen zet de disclaimer uit.

Wil je gebruikers niet meer vragen maar de registratie behouden, schakel de versie dan uit.
