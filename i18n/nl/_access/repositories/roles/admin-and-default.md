---
layout: default
title: "De rollen admin en default"
parent: "Rollen"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# De rollen admin en default
{: .no_toc }

De twee rollen die er altijd zijn
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wie alles mag, en wat iedereen krijgt.

Elke set rollen heeft een rol `admin` en een rol `default`, en de rollenpagina toont beide als **Vereist**: opslaan zonder een van beide wordt geweigerd.

---

## De rol admin

De leden van `admin` zijn beheerders: elk formulier, de designer, de instellingen en de gebruikers. Een rol met een andere naam maakt zijn leden ook beheerder met de [instelling `admin`](../role-options.html), zodat een team zijn eigen naamgeving houdt (`platformAdmins`, `infra_admins`). Als de rollen helemaal niet kunnen worden gelezen, krijgen de leden van `local/admins` nog steeds de rol `admin`, zodat ze zich kunnen aanmelden en ze herstellen.

---

## De rol default

Elke aangemelde gebruiker heeft de rol `default`, dus een formulier met `roles: [default]` staat open voor iedereen die zich kan aanmelden. Er is geen anonieme toegang: niemand krijgt deze rol zonder zich aan te melden. Hij noemt geen groepen en geen gebruikers, omdat hij al voor iedereen geldt, en kan ook de instelling `admin` niet zetten of de referenties, secret stores of runners beperken. Zijn `options` zijn de standaardwaarden voor iedereen, zoals beschreven onder [Rolinstellingen](../role-options.html).

---

## De oude naam, public

`default` heette vóór 7.0.0 `public`, en de oude naam blijft werken:

- **In een formulier** matcht `roles: [public]` nog elke gebruiker, dus formulieren in je repositories hoeven niet te wijzigen.
- **In de basisconfiguratie** wordt een rol met de naam `public` bij het laden hernoemd naar `default`, na een back-up.
- **In een rollenbestand** wordt de rol in de lokale map in het bestand zelf hernoemd. In een repository wordt hij als `default` aangeboden, met een waarschuwing in het log, totdat je hem in git hernoemt.
- **In een ytt-template** wordt de rol alleen hernoemd in wat hij produceert, met een waarschuwing; 8.0 weigert `public` daar.

Een set rollen met zowel een rol `default` als een rol `public` wordt geweigerd, omdat het dezelfde rol is.
