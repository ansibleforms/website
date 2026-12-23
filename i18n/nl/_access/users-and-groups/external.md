---
layout: default
title: "Externe gebruikers en groepen"
parent: "Gebruikers en groepen"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Externe gebruikers en groepen
{: .no_toc }

De gebruikers en groepen van LDAP, Entra ID en OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: externe gebruikers en groepen komen uit LDAP, Entra ID of OIDC. Deze pagina beschrijft wat de app van hen bewaart.

---

## De pagina van een externe gebruiker

Een gebruiker van LDAP, Entra ID of OIDC heeft zijn pagina op `/settings/users/<source>/<name>`, met `ldap`, `azuread` of `oidc` als bron, zoals `/settings/users/ldap/jdoe`. Die toont wat bij de laatste aanmelding van de gebruiker is vastgelegd, alleen-lezen, omdat de directory of de identity provider bepaalt wie de gebruiker is en wat zijn groepen zijn. Alleen de schakelaar **Aanmelden toestaan** en de rollen kunnen hier worden gewijzigd.

De tabbladen zijn die van een lokale gebruiker. **Details** heeft de schakelaar **Aanmelden toestaan**, de gebruikersnaam, de bron, de naam, het e-mailadres, wanneer de gebruiker voor het eerst is gezien en zijn laatste aanmelding. De schakelaar wordt vastgelegd met **Opslaan**. **Groepen** toont de groepen van de laatste aanmelding. **Rollen** toont de rollen van de gebruiker, met **Rol toevoegen** en **Uit rol verwijderen** voor de rollen die de gebruiker zelf noemen. **API-tokens** toont de API-tokens van de gebruiker, en **Intrekken** beëindigt er een meteen.

---

## Sessies beëindigen en een gebruiker vergeten

Rechtsboven meldt **Sessies beëindigen** de gebruiker nu overal af. **Vergeten** verwijdert het record, dat bij de volgende aanmelding terugkomt; zijn jobs, opgeslagen jobs en planningen blijven bestaan. Een geblokkeerde gebruiker kan niet worden vergeten, omdat hij dan weer binnen zou komen: de server antwoordt met `409`, dus sta eerst zijn aanmelding toe. Een gebruiker die alleen in de lijst staat omdat een rol hem noemt, heeft nog geen record, dus valt er niets te vergeten.

De groepen van dit record zijn ook de groepen waarmee de sessie van de gebruiker werkt, live gelezen. Een aangemelde gebruiker vergeten laat hem zonder groepen achter, en zonder de rollen die die groepen geven, totdat hij zich opnieuw aanmeldt.

---

## De pagina van een externe groep

Een externe groep heeft haar pagina op `/settings/groups/<source>/<name>`, met de tabbladen **Details**, **Gebruikers** (de gebruikers die er bij hun laatste aanmelding in zijn gezien), **Rollen** en **Formulieren**. Ze is alleen-lezen, op haar rollen na: **Rol toevoegen** en **Uit rol verwijderen** op het tabblad **Rollen** wijzigen welke rollen de groep noemen.
