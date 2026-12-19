---
layout: default
title: Account
parent: Je profiel
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Account
{: .no_toc }

Als wie je bent aangemeld
{: .fs-6 .fw-300 }

---

De weergave Account toont als wie je bent aangemeld en wat je toegang bepaalt. Vanaf 7.12.0 heeft ze drie tabbladen, elk een alleen-lezen tabel zoals de lijst onder **Instellingen > Toegang**, die alleen jou toont:

- **Gebruiker**: jouw rij van de gebruikerslijst, met je gebruikersnaam, de bron (lokaal account, LDAP, Microsoft Entra ID of OpenID Connect), e-mail en laatste aanmelding.
- **Groepen**: de groepen die met je aanmelding meekomen, zoals `local/admins` of `ldap/Domain Admins`.
- **Rollen**: de [rollen](../repositories/roles.html) die bij die groepen en je gebruiker passen. Ze bepalen welke formulieren je ziet en welke opties je hebt.

Elk tabblad heeft een eigen adres (`/profile/account/groups`, `/profile/account/roles`) en een eigen zoekvak, kolommen en export, zoals elke lijst. Vóór 7.12.0 was de weergave één kaart met rijen.
