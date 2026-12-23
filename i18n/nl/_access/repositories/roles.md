---
layout: default
title: "Rollen"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Rollen
{: .no_toc }

Welke formulieren gebruikers zien, en wat ze in de app mogen doen
{: .fs-6 .fw-300 }

---

Voor beheerders: de rollen bepalen wie zich mag aanmelden, welke formulieren elke gebruiker ziet en uitvoert, en wat hij verder in de app mag doen.

---

## Hoe rollen werken

Een rol noemt gebruikers en groepen, en iedereen die hij noemt, krijgt wat hij geeft. Een formulier somt in zijn `roles` de rollen op die het mogen uitvoeren.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # wie de rol krijgt
    options:
      allowJobRelaunch: true     # wat hij ze laat doen
```

| Vraag | Waar het antwoord staat |
|---|---|
| Welke formulieren ziet een gebruiker? | Die waarin een van zijn rollen staat, zie [Formulieren](../forms/) |
| Wat mag hij verder in de app doen? | De `options` van de rol: [Rolinstellingen](role-options.html) |
| Wat als een gebruiker meerdere rollen heeft? | Hij ziet de formulieren van alle rollen; een instelling die een ervan uitschakelt, blijft uit: [Hoe meerdere rollen samengaan](role-options.html#how-several-roles-combine) |
| Wat als geen enkele rol een gebruiker noemt? | Hij heeft nog steeds de [rol `default`](roles/admin-and-default.html#the-default-role), zoals elke aangemelde gebruiker |

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Wie een rol krijgt](roles/members.html) | Gebruikers en groepen, lokaal of extern, in een rol noemen |
| [De rollen admin en default](roles/admin-and-default.html) | De twee rollen die er altijd zijn |
| [Velden van een rol](roles/fields.html) | Alles wat een rol kan bevatten |
| [Rolinstellingen](role-options.html) | Wat een rol zijn leden laat doen, en hoe meerdere rollen samengaan |
| [De rollen in de app bewerken](roles/editing.html) | De pagina Rollen, de wizard ervan, en wie ze mag wijzigen |
| [Waar rollen worden bewaard](roles/files.html) | In een git-repository, of in een lokale map |
