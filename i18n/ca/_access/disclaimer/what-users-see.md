---
layout: default
title: "Què veuen els usuaris"
parent: "Avís legal"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Què veuen els usuaris
{: .no_toc }

El diàleg, quan torna a aparèixer i què respon l'API fins llavors
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: què canvia un avís legal activat per als usuaris i per als scripts.

---

## El diàleg

Amb una versió activada, tots els usuaris que inicien sessió la reben en un diàleg abans de res més, admins inclosos:

1. En llegeixen el títol i el text.
2. Marquen la casella i després fan clic a **Accepta**. **Rebutja**, en vermell, els tanca la sessió.

Des de la 7.3.0 la pàgina de darrere del diàleg es veu desenfocada fins que responen.

---

## Quan es torna a demanar als usuaris

Un usuari accepta cada versió una vegada, així que el proper inici de sessió no ho torna a demanar. Això sí que ho fa:

| Què fa un admin | A qui es torna a demanar |
|---|---|
| Activa [una altra versió](versions.html#enabling-a-version) | A cada usuari que no l'ha acceptada |
| Desa un [text modificat](versions.html#changing-the-text) amb **Demana-ho a tothom de nou** | A tots els usuaris |
| Fa servir [**Torna a demanar**](acceptances.html#asking-users-again) a les acceptacions | A aquests usuaris |

Reben el diàleg a la seva propera pàgina o acció, sense tornar a iniciar sessió.

---

## Què respon l'API

Fins que l'usuari accepta, l'API respon les crides de la seva sessió amb l'estat `403` i el codi `disclaimer_required`. Tres coses continuen funcionant:

- `/api/v2/disclaimer`, per llegir-lo, acceptar-lo o rebutjar-lo.
- `/api/v2/profile`, el perfil propi de l'usuari.
- Els esdeveniments en directe que segueix el navegador.

A un [token d'API](../profile/api-token.html) no se li demana mai, perquè un script no té ningú que faci clic.
