---
layout: default
title: "Accounts die admin geven"
parent: "Gebruikers en groepen"
nav_order: 5
translated_from: 039d1fab585d306325f61d6f7fa1457f82a0a9a4
---

# Accounts die admin geven
{: .no_toc }

De gebruikers en groepen die alleen een admin mag wijzigen
{: .fs-6 .fw-300 }

---

Voor beheerders die `showSettings` of, vanaf 7.13.0, `showAccessSettings` geven aan gebruikers zonder de rol admin.

De [rol admin](../repositories/roles/admin-and-default.html#the-admin-role) noemt lokale groepen en gebruikers, dus alleen een admin mag de accounts en groepen wijzigen die hij noemt. Vanaf 7.6.0 geldt hetzelfde voor elke andere rol met de [instelling `admin`](../repositories/role-options.html): hieronder staat de rol admin voor al die rollen. Van een lokaal account dat de rol admin noemt (zelf of via een van zijn groepen), kan een gebruiker met `showSettings` maar zonder de rol admin niets wijzigen: hij kan het niet blokkeren of verwijderen, noch de groepen of het wachtwoord ervan instellen of de API-tokens ervan intrekken. Hij kan ook geen groep aanmaken, hernoemen of verwijderen die de rol admin noemt, of er een gebruiker in plaatsen. Hetzelfde geldt voor een LDAP- of SSO-gebruiker die de rol admin krijgt: alleen een admin mag hem blokkeren, zijn sessies beëindigen, hem vergeten en zijn API-tokens intrekken. De server antwoordt op zo'n verzoek met `403`.

Een gebruiker met `showAccessSettings` maar zonder `showSettings` is verder beperkt: hij kan alleen de accounts en groepen wijzigen met niet meer rechten dan hijzelf, of die nu van een admin zijn of niet.
