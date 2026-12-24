---
layout: default
title: "Versions"
parent: "Avís legal"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versions
{: .no_toc }

Afegir, activar, canviar i suprimir una versió de l'avís legal
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: cada versió conserva un text tal com es va acceptar, així que sempre pots saber què ha acceptat un usuari.

---

## La llista de versions

Des de la 7.3.0 **Configuració > Accés > Avís legal** llista les versions, l'última primer:

| Columna | Significat |
|---|---|
| **Activat** | Si aquesta és la versió que accepten els usuaris; com a màxim n'hi ha una d'activada |
| **Versió** | El seu número, comptant des d'1 |
| **Títol** | El títol del seu diàleg |
| **Publicat per** | Qui l'ha afegida |
| **Publicat** | Quan |
| **Acceptacions** | Quants usuaris l'han acceptada |

Un clic en una fila, o **Edita** al menú de la fila, obre la [pàgina de la versió](#a-versions-page). El menú també té **Activa** o **Desactiva**, i **Suprimeix**.

---

## Afegir una versió

**Afegeix un avís** obre un diàleg per a una versió nova, amb el número següent, que no queda activada fins que l'activis:

| Camp | Significat |
|---|---|
| **Títol** | El títol del diàleg, com ara Condicions d'ús, de 200 caràcters com a màxim |
| **Text** | El que accepten els usuaris, com a màxim 20000 caràcters. Text pla: es conserven els salts de línia |
| **Casella** | El que marquen els usuaris abans de poder acceptar, al principi "He llegit i accepto aquestes condicions.", de 200 caràcters com a màxim |

Tots tres són obligatoris. La versió activada fins aleshores continua sent la que accepten els usuaris, així que pots preparar un text nou per endavant.

---

## La pàgina d'una versió

Des de la 7.3.0 cada versió té una pàgina pròpia, amb dues pestanyes:

| Pestanya | Què conté |
|---|---|
| **Detalls** | El títol, el text, el text de la casella i l'interruptor **Activat**, tots escrits per **Desa** |
| **Acceptacions** | Qui ha acceptat aquesta versió, vegeu [Acceptacions](acceptances.html) |

**Previsualització** mostra el diàleg tal com el veuran els usuaris, amb els teus canvis abans de desar-los. El quadre de cerca de sobre les pestanyes cerca a totes dues alhora: els camps de **Detalls** i les files d'**Acceptacions**.

---

## Activar una versió

**Activa** al menú d'una fila, o l'interruptor **Activat** a la pàgina de la versió, converteix aquesta versió en la que accepten els usuaris i desactiva les altres.

Als usuaris que ja havien acceptat aquella versió no se'ls torna a demanar, així que es pot tornar a activar una versió anterior sense demanar-ho a tothom.

**Desactiva** a la versió activada apaga l'avís legal fins que es torna a activar una versió; les versions i les acceptacions es conserven.

---

## Canviar el text

**Desa** sobre un títol, un text o un text de la casella modificats que els usuaris ja havien acceptat pregunta **Tornar-ho a demanar a tothom?**:

| Resposta | Què passa |
|---|---|
| **Demana-ho a tothom de nou** | S'esborren les acceptacions d'aquesta versió, i cada usuari la torna a acceptar |
| **Mantén com a correcció** | El text es reescriu, per exemple per corregir una errada, i les acceptacions continuen comptant: no es torna a demanar a ningú |

Una versió que encara no ha acceptat ningú es desa sense preguntar.

Totes dues respostes substitueixen el text que els usuaris havien acceptat. Quan l'hagis de conservar, juntament amb qui l'ha acceptat, [afegeix una versió nova](#adding-a-version) i activa aquesta.

---

## Suprimir una versió

**Suprimeix**, al menú de la fila o a la pàgina de la versió, elimina la versió **i el registre de qui l'ha acceptat**. Suprimir la versió activada apaga l'avís legal.

Per deixar de demanar-ho als usuaris però conservar el registre, desactiva la versió.
