---
layout: default
title: "Account e password"
parent: "Il tuo profilo"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Account e password
{: .no_toc }

Con quale utente hai effettuato l'accesso, e come cambiare la password di un account locale
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per ogni utente: le viste **Account** e **Password** del tuo [profilo](./).

---

## Account

La vista Account mostra con quale utente hai effettuato l'accesso e cosa determina i tuoi accessi. Dalla 7.12.0 ha tre schede, ognuna una tabella come la sua lista in **Impostazioni > Accesso**, che mostra solo te:

- **Utente**: la tua riga dell'elenco degli utenti, con il tuo nome utente, la sua origine (un account locale, LDAP, Microsoft Entra ID o OpenID Connect), l'email e l'ultimo accesso. Un clic su di essa apre la tua pagina, dove cambi la tua descrizione e, per un account locale, l'email a cui AnsibleForms invia le tue mail. L'email di un account LDAP, Entra ID o OpenID Connect viene dalla sua directory a ogni accesso.
- **Gruppi**: i gruppi che arrivano con il tuo accesso, come `local/admins` o `ldap/Domain Admins`.
- **Ruoli**: i [ruoli](../repositories/roles.html) che corrispondono a quei gruppi e al tuo utente. Determinano quali moduli vedi e quali opzioni hai.

Ogni scheda ha il proprio indirizzo (`/profile/account/groups`, `/profile/account/roles`) e la propria ricerca, colonne ed esportazione, come ogni elenco. Prima della 7.12.0 la vista era una scheda di righe.

---

## Password

Inserisci la password attuale e quella nuova due volte, poi fai clic su **Cambia password**. Questo termina tutte le tue sessioni, quindi accedi di nuovo con la nuova password.

Gli account LDAP, Entra ID e OpenID Connect cambiano invece la password presso quel provider.
