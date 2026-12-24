---
layout: default
title: "Gebruikers en groepen"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# Gebruikers en groepen
{: .no_toc }

De lokale gebruikers en groepen, de LDAP- en single sign-on-gebruikers en -groepen ernaast, en een aanmelding blokkeren
{: .fs-6 .fw-300 }

---

Voor beheerders: beheer wie zich mag aanmelden onder **Instellingen > Toegang > Gebruikers** en **Groepen**, met de rolinstelling `showSettings`. Vanaf 7.13.0 is de [instelling](repositories/role-options.html) `showAccessSettings` alleen al genoeg, voor de accounts en groepen met niet meer rechten dan jijzelf.

De ingebouwde admin, de aanmeldvolgorde en de rolkoppeling van lokale accounts staan op [Lokale accounts](authentication/local.html).

---

## De lijsten

De lijsten **Gebruikers** en **Groepen** tonen de lokale gebruikers en groepen en, daarnaast, die van LDAP en single sign-on. Een gebruiker of groep van LDAP, Entra ID of OIDC staat in de lijst zodra die zich heeft aangemeld (of bij een aanmelding is gezien), of zodra een rol die noemt. De kolom **Bron** zegt waar elk vandaan komt: Lokaal, LDAP, Microsoft Entra ID of OIDC. Vanaf 7.3.0 heeft de lijst **Gebruikers** ook een kolom **Laatst aangemeld**, die zegt wanneer elke gebruiker zich voor het laatst heeft aangemeld.

Een rij opent de pagina van de gebruiker of groep. **Gebruiker toevoegen** en **Groep toevoegen** maken een lokale aan. Vanaf 7.8.0 kunnen de lokale gebruikers en groepen ook in een git-repository worden bewaard, zie [Configuratie als code](repositories/config-types.html#users-and-groups).

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Lokale gebruikers](users-and-groups/local-user.html) | Een gebruiker toevoegen, zijn pagina en zijn groepen |
| [Lokale groepen](users-and-groups/local-group.html) | Een groep toevoegen, haar gebruikers en haar rollen |
| [Externe gebruikers en groepen](users-and-groups/external.html) | De gebruikers en groepen van LDAP, Entra ID en OIDC |
| [Een aanmelding blokkeren](users-and-groups/blocking-a-sign-in.html) | Een gebruiker buiten houden zonder iets te verwijderen |
| [Accounts die admin geven](users-and-groups/admin-accounts.html) | De gebruikers en groepen die alleen een admin mag wijzigen |
