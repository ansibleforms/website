---
layout: default
title: "Je goedkeuringen delegeren"
parent: "Goedkeuringen"
nav_order: 2
translated_from: d0d7990c4217b9e8c59d9414565dba717b41ff6a
---

# Je goedkeuringen delegeren
{: .no_toc }

Laat iemand anders voor je goedkeuren als je weg bent
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor iedereen die jobs goedkeurt: wat een gedelegeerde mag doen, en hoe je er een aanwijst.

---

## Wat een delegatie doet

Vanaf 7.12.0 geeft een delegatie je goedkeuringen een tijdje aan iemand anders, voor een vakantie bijvoorbeeld. Ze gaat naar een van drie:

- **Een gebruiker**: die gebruiker stemt voor jou.
- **Een groep**: elk lid van de groep stemt voor jou.
- **Een rol**: iedereen met de rol stemt voor jou.

Van de eerste tot de laatste dag, beide inbegrepen, in de tijdzone van de app (**Instellingen > Uiterlijk > Standaardwaarden**), keurt je gedelegeerde voor jou goed of af in elke goedkeuringsfase die jou noemt: via een van je rollen, een van je groepen of je gebruiker. Zie [Delegatie](../../forms/approval.html#delegation) op de pagina van de goedkeuring.

- Een groep of rol wordt bij het stemmen gecontroleerd: wie er dan in zit, mag voor jou stemmen.
- Je telt één keer mee in het quorum van de fase, wie er ook voor jou stemt.
- De stemmen van de job zeggen wie stemde en voor wie: `approved by john, for ldap/maria`.
- Via een groep of rol zeggen ze ook welke: `approved by john (ldap/DBAs), for ldap/maria`.
- Je gedelegeerde keurt nooit namens jou een job goed die je zelf startte, tenzij de goedkeuring `allowSelf` zet, maar mag hem wel afwijzen.
- Je gedelegeerde kan niet doorgeven wat jij delegeerde, en een delegatie doet niets zolang een van jullie geblokkeerd is.
- De bel en **Jobs > Wacht op goedkeuring** tonen je gedelegeerde de jobs die op jou wachten. Een bericht gaat nog steeds alleen naar de adressen en kanalen die het formulier noemt, dus vertel het je gedelegeerde, of gebruik een gedeeld kanaal.
- Je gedelegeerde kan ook vanuit Slack stemmen: de stem telt daar voor jou zoals in de app.
- Groepen zijn die van de laatste aanmelding: een externe gebruiker (LDAP of SSO) die zich nooit aanmeldde, heeft er nog geen.

---

## De weergave Goedkeuringen

Vanaf 7.12.0 heeft **Profiel > Goedkeuringen** twee tabbladen, elk een tabel met het aantal naast de naam:

- **Mijn delegaties** (`/profile/approvals`): de delegaties die je gaf, met **Gedelegeerd aan**, de eerste en laatste dag en een opmerking.
- **Aan mij gedelegeerd** (`/profile/approvals/to-me`): de delegaties die jou bereiken, met **Gedelegeerd door**, alleen-lezen.

**Aan mij gedelegeerd** toont die je op naam kreeg, en die je bereiken via een van je groepen of rollen. De kolom **Gedelegeerd aan** laat zien welke. Elk tabblad heeft de gewone zoekfunctie, **Kolommen** en **Exporteer CSV** op de titelregel.

---

## Een nieuwe delegatie

**Nieuwe delegatie**, op de titelregel van **Mijn delegaties**, opent een dialoogvenster. Het eerste veld, **Delegeren aan**, kiest de soort: **Gebruiker**, **Groep** of **Rol**. Het veld eronder volgt de keuze:

- **Gebruiker**: `ldap/maria`. Wie voor jou goedkeurt, als type/naam; een losse naam is lokaal.
- **Groep**: `ldap/DBAs`. Elk lid van de groep mag voor jou goedkeuren.
- **Rol**: `dba`. Iedereen met de rol mag voor jou goedkeuren.

Een rol kies je uit een lijst met elke rol van de app. Een gebruiker of een groep typ je: het veld stelt je eigen groepen voor, en alle gebruikers en groepen als je die in de instellingen mag zien. Een naam die het niet kent, wordt toch aanvaard, zoals een externe gebruiker (LDAP of SSO) die zich nog niet heeft aangemeld.

Dan **Begin** en **Einde**, de eerste en de laatste dag, en een optionele **Opmerking**, bijvoorbeeld de reden.

- Een delegatie aan jezelf, een die eindigt voor ze begint, of een die overlapt met een andere van jou wordt geweigerd.
- **Delegatie verwijderen**, in het menu van een rij, beëindigt er een.
- Een delegatie die in een repository of in de config seed staat, toont in plaats daarvan een slot en wordt daar gewijzigd.
- Een delegatie die is afgelopen, staat niet meer in de lijst.
- Met de [rolinstelling](../../repositories/role-options.html) `allowApprovalDelegation` uitgeschakeld kun je niet delegeren, en tellen de delegaties die je al hebt gemaakt niet meer.
