---
layout: default
title: "Account en wachtwoord"
parent: "Je profiel"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Account en wachtwoord
{: .no_toc }

Als wie je bent aangemeld, en het wachtwoord van een lokaal account wijzigen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor elke gebruiker: de weergaven **Account** en **Wachtwoord** van je [profiel](./).

---

## Account

De weergave Account toont als wie je bent aangemeld en wat je toegang bepaalt. Vanaf 7.12.0 heeft ze drie tabbladen, elk een tabel zoals de lijst onder **Instellingen > Toegang**, die alleen jou toont:

- **Gebruiker**: jouw rij uit de gebruikerslijst, met je gebruikersnaam, de bron ervan (een lokaal account, LDAP, Microsoft Entra ID of OpenID Connect), je e-mailadres en je laatste aanmelding. Een klik erop opent je eigen pagina, waar je je beschrijving wijzigt en, voor een lokaal account, het e-mailadres waar AnsibleForms je mails naartoe stuurt. Het e-mailadres van een account van LDAP, Entra ID of OpenID Connect komt bij elke aanmelding uit de directory ervan.
- **Groepen**: de groepen die met je aanmelding meekomen, zoals `local/admins` of `ldap/Domain Admins`.
- **Rollen**: de [rollen](../repositories/roles.html) die bij die groepen en je gebruiker passen. Ze bepalen welke formulieren je ziet en welke opties je hebt.

Elk tabblad heeft een eigen adres (`/profile/account/groups`, `/profile/account/roles`) en een eigen zoekvak, kolommen en export, zoals elke lijst. Vóór 7.12.0 was de weergave één kaart met rijen.

---

## Wachtwoord

Voer je huidige wachtwoord in en twee keer het nieuwe, en klik dan op **Wachtwoord wijzigen**. Dit beëindigt al je sessies, dus meld je je daarna opnieuw aan met het nieuwe wachtwoord.

Accounts van LDAP, Entra ID en OpenID Connect wijzigen hun wachtwoord in plaats daarvan bij die provider.
