---
layout: default
title: "Lokale groepen"
parent: "Gebruikers en groepen"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Lokale groepen
{: .no_toc }

Een groep toevoegen, haar gebruikers en haar rollen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: geef meerdere lokale gebruikers in één keer dezelfde rollen.

---

## Een groep toevoegen

Sinds 7.8.0 opent **Groep toevoegen** de wizard **Nieuwe groep** in drie stappen: **Details** (de naam en de beschrijving), **Gebruikers** (de lokale gebruikers die in de groep komen) en **Rollen** (de rollen die ze krijgt, zodat haar gebruikers ze hebben). Alleen de naam is verplicht. **Opslaan**, op de laatste stap, maakt de groep aan, voegt daarna de gebruikers toe en geeft de rollen: wat mislukt, wordt in een melding genoemd, en de groep blijft bestaan.

---

## De pagina van een groep

De pagina van een groep, `/settings/groups/<id>`, heeft deze tabbladen:

| Tabblad | Wat het toont |
|---|---|
| **Details** | De naam en de beschrijving |
| **Gebruikers** | De gebruikers in de groep; **Gebruiker toevoegen** voegt er een toe, het menu van een rij of de selectievakjes verwijderen er een |
| **Rollen** | De rollen die de groep noemen; **Rol toevoegen** geeft haar er een, **Uit rol verwijderen** neemt die weer af |
| **Formulieren** | De formulieren die die rollen openen |

Een groep met gebruikers kan niet worden verwijderd: verwijder eerst de gebruikers. De groep `admins` kan nooit worden verwijderd of hernoemd.
