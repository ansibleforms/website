---
layout: default
title: "Els rols admin i default"
parent: "Rols"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# Els rols admin i default
{: .no_toc }

Els dos rols que hi són sempre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: qui ho té tot, i què rep tothom.

Cada conjunt de rols té un rol `admin` i un rol `default`, i la pàgina de rols mostra tots dos com a **Obligatori**: es rebutja desar sense algun dels dos.

---

## El rol admin

Els membres d'`admin` són administradors: tots els formularis, el dissenyador, la configuració i els usuaris. Un rol amb un altre nom també fa administradors els seus membres amb l'[opció `admin`](../role-options.html), de manera que un equip conserva la seva nomenclatura (`platformAdmins`, `infra_admins`). Quan els rols no es poden llegir de cap manera, els membres de `local/admins` continuen rebent el rol `admin`, de manera que poden iniciar sessió i corregir-los.

---

## El rol default

Tots els usuaris que han iniciat sessió tenen el rol `default`, de manera que un formulari amb `roles: [default]` està obert a tothom qui pot iniciar sessió. No hi ha accés anònim: ningú no rep aquest rol sense iniciar sessió. No nomena cap grup ni cap usuari, perquè ja s'aplica a tothom, i tampoc no pot definir l'opció `admin` ni limitar les credencials, els magatzems de secrets o els runners. Les seves `options` són els valors predeterminats de tothom, tal com es descriu a [Opcions de rol](../role-options.html).

---

## El seu nom antic, public

`default` es deia `public` abans de la 7.0.0, i el nom antic continua funcionant:

- **En un formulari**, `roles: [public]` continua coincidint amb tots els usuaris, així que els formularis dels teus repositoris no necessiten cap canvi.
- **A la configuració base**, un rol anomenat `public` es reanomena `default` quan es carrega, després de fer una còpia de seguretat.
- **En un fitxer de rols**, si és a la carpeta local, es reanomena al fitxer mateix. Si és en un repositori, se serveix com a `default`, amb un avís al registre, fins que el reanomenes a git.
- **En una plantilla ytt**, el rol només es reanomena en el que produeix, amb un avís; la 8.0 hi rebutja `public`.

Es rebutja un conjunt de rols que té alhora un rol `default` i un rol `public`, perquè són el mateix rol.
