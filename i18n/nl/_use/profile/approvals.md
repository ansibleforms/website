---
layout: default
title: Goedkeuringen
parent: Je profiel
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Goedkeuringen
{: .no_toc }

Draag je goedkeuringen over aan een andere gebruiker tijdens je afwezigheid
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat een delegatie doet

Vanaf 7.12.0 draagt een delegatie je goedkeuringen een tijdje over aan een andere gebruiker, bijvoorbeeld tijdens een vakantie.

Van de eerste tot de laatste dag, beide inbegrepen, in de tijdzone van de app (**Instellingen > Uiterlijk > Standaardwaarden**), keurt je gedelegeerde voor jou goed of af in elke goedkeuringsfase die jou noemt: via een van je rollen, een van je groepen of je gebruiker. De stemmen van de job zeggen wie stemde en voor wie, `approved by john, for ldap/maria`, en je telt één keer mee in het quorum van de fase, wie er ook stemt. Zie [Delegatie](../forms/approval.html#delegation) op de pagina van de goedkeuring.

- Je gedelegeerde stemt nooit voor jou op een job die je zelf startte, tenzij de goedkeuring `allowSelf` zet.
- Je gedelegeerde kan niet doorgeven wat jij delegeerde, en een delegatie doet niets zolang een van jullie geblokkeerd is.
- Je groepen zijn die van je laatste aanmelding: een directorygebruiker die zich nooit aanmeldde, heeft er nog geen.

---

## Je delegaties

**Profiel > Goedkeuringen** toont je delegaties, met de gebruiker, de eerste en laatste dag en een opmerking. **Nieuwe delegatie**, op de titelregel, opent een dialoogvenster:

| Veld | Wat het verwacht |
|---|---|
| **Delegeren aan** | De gebruiker, als `<type>/<username>`: `ldap/john`, `entraid/anna`, of een losse naam voor een lokale gebruiker |
| **Begin**, **Einde** | De eerste en de laatste dag |
| **Opmerking** | Optioneel, bijvoorbeeld waarom |

Een delegatie aan jezelf, een die eindigt voor ze begint, of een die overlapt met een andere van jou wordt geweigerd. **Delegatie verwijderen**, in het menu van een rij, beëindigt er een. Een delegatie die in een repository staat, toont in plaats daarvan een slot en wordt in haar bestanden gewijzigd.

Daaronder toont **Aan mij gedelegeerd** de delegaties die anderen jou gaven, alleen-lezen.

---

## Wie mag delegeren

Elke gebruiker mag dat, tenzij een van zijn rollen de roloptie `allowApprovalDelegation` uitzet (zie [Rolinstellingen](../repositories/roles.html#role-options)). Dan zegt de weergave dat en biedt geen **Nieuwe delegatie**.

---

## Alle delegaties, in de instellingen

**Instellingen > Toegang > Delegaties** toont de delegaties van alle gebruikers, voor een admin. **Nieuw** en **Bewerken** openen hetzelfde dialoogvenster, ook met **Gebruiker**. Een delegatie kan ook uit een repository komen met het gebruikstype **Delegaties**, in een lijst `controller_approval_delegations:` (zie [Configuratie in git](../repositories/config-as-code.html#approval-delegations)), of uit de sectie `approval_delegations:` van de seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Elk item wordt herkend aan zijn gebruiker en zijn eerste dag.
