---
layout: default
title: Account
parent: Il tuo profilo
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Account
{: .no_toc }

Con quale utente hai effettuato l'accesso
{: .fs-6 .fw-300 }

---

La vista Account mostra con quale utente hai effettuato l'accesso e cosa determina i tuoi accessi. Dalla 7.12.0 ha tre schede, ognuna una tabella in sola lettura come la sua lista in **Impostazioni > Accesso**, che mostra solo te:

- **Utente**: la tua riga dell'elenco utenti, con nome utente, origine (account locale, LDAP, Microsoft Entra ID o OpenID Connect), email e ultimo accesso.
- **Gruppi**: i gruppi che arrivano con il tuo accesso, come `local/admins` o `ldap/Domain Admins`.
- **Ruoli**: i [ruoli](../repositories/roles.html) che corrispondono a quei gruppi e al tuo utente. Determinano quali moduli vedi e quali opzioni hai.

Ogni scheda ha il proprio indirizzo (`/profile/account/groups`, `/profile/account/roles`) e la propria ricerca, colonne ed esportazione, come ogni elenco. Prima della 7.12.0 la vista era una scheda di righe.
