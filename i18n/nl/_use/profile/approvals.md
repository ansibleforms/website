---
layout: default
title: Goedkeuringen
parent: Je profiel
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Goedkeuringen
{: .no_toc }

Je goedkeuringen naar een gebruiker, groep of rol als je weg bent
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat een delegatie doet

Vanaf 7.12.0 geeft een delegatie je goedkeuringen een tijdje aan iemand anders, voor een vakantie bijvoorbeeld. Ze gaat naar een van drie:

- **Een gebruiker**: die gebruiker stemt voor jou.
- **Een groep**: elk lid van de groep stemt voor jou.
- **Een rol**: iedereen met de rol stemt voor jou.

Van de eerste tot de laatste dag, beide inbegrepen, in de tijdzone van de app (**Instellingen > Uiterlijk > Standaardwaarden**), keurt je gedelegeerde voor jou goed of af in elke goedkeuringsfase die jou noemt: via een van je rollen, een van je groepen of je gebruiker. Zie [Delegatie](../forms/approval.html#delegation) op de pagina van de goedkeuring.

- Een groep of rol wordt bij het stemmen gecontroleerd: wie er dan in zit, mag voor jou stemmen.
- Je telt één keer mee in het quorum van de fase, wie er ook voor jou stemt.
- De stemmen van de job zeggen wie stemde en voor wie: `approved by john, for ldap/maria`.
- Via een groep of rol zeggen ze ook welke: `approved by john (ldap/DBAs), for ldap/maria`.
- Je gedelegeerde stemt nooit voor jou op een job die je zelf startte, tenzij de goedkeuring `allowSelf` zet.
- Je gedelegeerde kan niet doorgeven wat jij delegeerde, en een delegatie doet niets zolang een van jullie geblokkeerd is.
- Je groepen zijn die van je laatste aanmelding: een directorygebruiker die zich nooit aanmeldde, heeft er nog geen.

---

## De weergave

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

Tijdens het typen stelt het je eigen groepen en rollen voor, en alle gebruikers, groepen en rollen als je die in de instellingen mag zien. Een onbekende naam wordt toch aanvaard, zoals een directorygebruiker die nog niet heeft aangemeld.

Dan **Begin** en **Einde**, de eerste en de laatste dag, en een optionele **Opmerking**, bijvoorbeeld de reden.

- Een delegatie aan jezelf, een die eindigt voor ze begint, of een die overlapt met een andere van jou wordt geweigerd.
- **Delegatie verwijderen**, in het menu van een rij, beëindigt er een.
- Een delegatie die in een repository staat, toont in plaats daarvan een slot en wordt in haar bestanden gewijzigd.

---

## Wie mag delegeren

Elke gebruiker mag dat, tenzij een van zijn rollen de roloptie `allowApprovalDelegation` uitzet (zie [Rolinstellingen](../repositories/roles.html#role-options)). Dan zegt de weergave dat en biedt geen **Nieuwe delegatie**.

---

## Alle delegaties, in de instellingen

**Instellingen > Toegang > Delegaties** toont de delegaties van alle gebruikers, voor een admin, met het pictogram van een gebruiker, een groep of een rol voor elke gedelegeerde. **Nieuw** en **Bewerken** openen hetzelfde dialoogvenster, ook met **Gebruiker**. Een delegatie kan ook uit een repository komen met het gebruikstype **Delegaties**, in een lijst `controller_approval_delegations:` (zie [Configuratie in git](../repositories/config-as-code.html#approval-delegations)), of uit de sectie `approval_delegations:` van de seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` is `user`, `group` of `role`, `user` als het ontbreekt, en zegt wat `delegate_to` noemt.

Elk item wordt herkend aan zijn gebruiker en zijn eerste dag.
