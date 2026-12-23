---
layout: default
title: "Waar rollen worden bewaard"
parent: "Rollen"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Waar rollen worden bewaard
{: .no_toc }

In een git-repository, of in een lokale map
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders die de rollen in bestanden bewaren: waar ze staan, en hoe ze worden gecontroleerd.

---

## De rollen in een repository

De rollen zijn een lijst onder `controller_roles:`, gelezen uit de repository met het gebruikstype **Rollen**, hoogstens één repository.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Het gebruikstype **Rollen** staat onder **Toegang** in de stap **Gebruik** van een repository (zie [De gebruikstypen](../config-as-code.html#the-usage-types)). Elk YAML-bestand van de repository, met elke naam en in elke map, dat `controller_roles:` op het hoogste niveau geeft, bevat rollen: één bestand kan ze allemaal bevatten, of ze kunnen over meerdere zijn verspreid, gebruikt in de volgorde van hun bestanden. Een rol wordt herkend aan zijn naam, dus hij wordt één keer gegeven, in één bestand.

---

## Hoe het bestand wordt gecontroleerd

Elke rol wordt apart gecontroleerd: een ongeldige wordt apart geweigerd, terwijl zijn laatst gelezen versie in gebruik blijft, en de andere worden gebruikt. Een rol die een lokale groep of gebruiker, een runner of een secret store noemt die er niet is, wordt gebruikt zoals hij is, en de naam wordt gemeld op de pagina van de repository en in haar pull-uitvoer, zodat een tikfout niet onopgemerkt blijft. De rollen `admin` en `default` zijn er altijd: een die een pull niet meer geeft, houdt zijn laatste versie, anders bevat `admin` `local/admins` en `default` niets meer dan de standaardwaarden van de app.

---

## Zonder repository

Zonder repository ervoor zijn de rollen bestanden van de lokale map [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) vanaf 7.11.0, in hetzelfde formaat en op dezelfde manier gecontroleerd, bewerkt op de pagina **Rollen**. Vanaf 7.12.0 begint een nieuwe installatie daar met een `roles.yaml` met de rollen `admin` en `default`. De rollen van `config.yaml`, verouderd, verhuizen bij het starten naar `roles.yaml` in die map (zie [Waar de rollen, categorieën en constanten worden bewaard](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). **Rollen** inschakelen voor een repository schrijft ze ernaar, wachtend op haar **Push** (zie [Een gebruik in- of uitschakelen](../config-as-code.html#turning-a-usage-on-or-off)).
