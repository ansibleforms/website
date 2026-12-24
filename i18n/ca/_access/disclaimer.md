---
layout: default
title: "Avís legal"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# Avís legal
{: .no_toc }

Condicions que cada usuari accepta una vegada abans d'utilitzar l'aplicació, registrades amb qui ha acceptat quina versió i quan
{: .fs-6 .fw-300 }

---

Per a administradors: demana a tots els usuaris que acceptin unes condicions d'ús, a **Configuració > Accés > Avís legal**, amb l'opció de rol `showSettings` o, des de la 7.13.0, `showAccessSettings`.

---

## Com funciona

Un avís legal és un títol, un text i una casella, desats en versions numerades:

1. [Afegeixes una versió](disclaimer/versions.html#adding-a-version) amb el teu text. Encara no la veu ningú.
2. L'[actives](disclaimer/versions.html#enabling-a-version). Com a màxim hi ha una versió activada: la que accepten els usuaris.
3. Cada usuari [l'accepta una vegada](disclaimer/what-users-see.html), després d'iniciar sessió, i fins llavors l'aplicació no li deixa fer res més.
4. Cada [acceptació](disclaimer/acceptances.html) queda registrada: qui, quina versió, quan i des d'on.

Sense cap versió activada, no es demana res a ningú.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Què veuen els usuaris](disclaimer/what-users-see.html) | El diàleg, quan torna a aparèixer i què respon l'API fins llavors |
| [Versions](disclaimer/versions.html) | Afegir, activar, canviar i suprimir una versió |
| [Acceptacions](disclaimer/acceptances.html) | Qui ho ha acceptat, i com tornar-ho a demanar a alguns usuaris |
| [A git](disclaimer/in-git.html) | Desar les versions en un repositori o al config seed |

Des de la 7.3.0 la pàgina llista totes les versions, i cada versió té una pàgina pròpia. Fins a la 7.2 tenia en canvi tres pestanyes (**General**, **Versions** i **Acceptacions**); l'actualització conserva totes les versions.
