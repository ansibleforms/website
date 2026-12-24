---
layout: default
title: "Delegaties beheren"
parent: "Goedkeuringen"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Delegaties beheren
{: .no_toc }

Wie mag delegeren, en de delegaties van elke gebruiker
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de rolinstelling, de lijst in de instellingen, en delegaties die in bestanden staan.

---

## Wie mag delegeren

Elke gebruiker mag dat, tenzij een van zijn rollen de rolinstelling `allowApprovalDelegation` uitzet (zie [Rolinstellingen](../../repositories/role-options.html)). Dan zegt de weergave dat en biedt geen **Nieuwe delegatie**.

---

## Alle delegaties, in de instellingen

**Instellingen > Toegang > Delegaties** toont de delegaties van alle gebruikers, voor wie de rolinstelling `showSettings` of, vanaf 7.13.0, `showAccessSettings` heeft, met het pictogram van een gebruiker, een groep of een rol voor elke gedelegeerde. **Delegatie toevoegen** en **Bewerken** openen hetzelfde dialoogvenster, ook met **Gebruiker**. Een delegatie kan ook uit een repository komen met het gebruikstype **Delegaties**, in een lijst `controller_approval_delegations:` (zie [Configuratie als code](../../repositories/config-types.html#approval-delegations)), of uit de sectie `approval_delegations:` van de config seed:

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

`delegate_type` is `user`, `group` of `role`, `user` als het ontbreekt, en zegt wat `delegate_to` noemt. Elk item wordt gevonden via zijn gebruiker en zijn eerste dag.
