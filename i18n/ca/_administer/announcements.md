---
layout: default
title: "Anuncis"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Anuncis
{: .no_toc }

Missatges sota la capçalera per a tothom, com ara una finestra de manteniment, cadascun des del seu inici fins al seu final
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: avisa tots els usuaris d'una finestra de manteniment o d'una incidència, a **Configuració > Aparença > Anuncis**.

La pàgina necessita l'opció de rol `showSettings` o `showAppearanceSettings`. Des de la 7.3.0 és una sola llista, i cada anunci té la seva pròpia pàgina i el seu interruptor Activat.

---

## On es mostren

Els anuncis es mostren com una línia sota la capçalera de cada pàgina, per a tots els usuaris que han iniciat sessió, cadascun amb el color del seu tipus.

Se'n poden mostrar diversos d'activats alhora, el més recent primer. La pàgina d'inici de sessió i un formulari incrustat en un altre lloc web no en mostren cap.

Cadascun té un botó per tancar-lo. Un anunci tancat continua tancat en aquella pestanya del navegador fins que es tanca la pestanya, o fins que canvia el seu missatge o la seva data de final. Un anunci desat arriba alhora a tots els navegadors oberts; un que arriba a la seva data d'inici o de final s'hi mostra o s'hi amaga en menys d'un minut.

---

## Afegir-ne un

**Afegeix un anunci** obre un assistent de dos passos. **Missatge** pregunta què diu:

| Camp | Significat |
|---|---|
| **Missatge** | El text, com a màxim 500 caràcters. Obligatori. |
| **Tipus** | El seu color i la seva icona: blau per a Informació (el predeterminat), ambre per a Advertència, vermell per a Perill |

**Quan** pregunta quan es mostra:

| Camp | Significat |
|---|---|
| **Data d'inici** | Es mostra a partir d'aquest moment. Deixa-la buida per mostrar-lo de seguida. |
| **Data de final** | En aquest moment s'amaga i se suprimeix. Deixa-la buida per conservar-lo fins que el suprimeixis. |

La data de final ha de ser posterior a la data d'inici i ha de ser en el futur.

---

## La llista

**Configuració > Aparença > Anuncis** llista tots els anuncis que no han acabat, amb aquestes columnes:

| Columna | Significat |
|---|---|
| **Activat** | Si es mostra sota la capçalera des del seu inici fins al seu final (des de la 7.3.0) |
| **Missatge** | El text sota la capçalera |
| **Tipus** | Informació, Advertència o Perill |
| **Data d'inici** | Quan comença a mostrar-se; `–` quan es mostra de seguida |
| **Data de final** | Quan acaba; `–` quan es mostra fins que se suprimeix |
| **Creat per** | Qui l'ha afegit |

Un clic en una fila, o **Edita** al menú de la seva fila, obre la pàgina de l'anunci. El menú també té **Activa** o **Desactiva**, i **Suprimeix**.

Quan passa la seva data de final, l'anunci se suprimeix: la llista només conserva els que han de venir i els que s'estan mostrant.

---

## La pàgina d'un anunci

Des de la 7.3.0, cada anunci s'obre a la seva pròpia pàgina, a `/settings/announcements/<id>`, amb una pestanya, **Detalls**.

Conté el missatge, el tipus, les dates d'inici i de final i l'interruptor **Activat**, tots escrits per **Desa**. **Suprimeix** elimina l'anunci. El títol de la pàgina l'anomena pels primers caràcters del seu missatge.

---

## Activar o desactivar un anunci

Des de la 7.3.0, cada anunci s'activa o es desactiva per separat, amb el seu interruptor **Activat**.

Un anunci nou està activat. **Desactiva** al menú de la seva fila l'amaga a l'instant de sota la capçalera i el conserva a la llista, i **Activa** el torna a mostrar des de la seva data d'inici fins a la seva data de final. L'interruptor **Activat** de la seva pàgina fa el mateix un cop desat amb **Desa**.

---

## Anuncis com a codi

Des de la 7.8.0 el [config seed](seed/) pot declarar anuncis a la seva secció `announcements`, i un repositori els pot contenir per a la [Configuració com a codi](repositories/config-as-code.html).

Allà un anunci també té un nom, pel qual es troba. Vegeu [Etiquetes i anuncis](repositories/config-types.html#labels-and-announcements) per al format. Un anunci declarat al seed continua sent editable a l'aplicació, i la propera aplicació del seed torna a escriure els seus valors allà on difereixen.

---

## L'interruptor Mostra els anuncis de la 7.2

Fins a la 7.2, una pestanya **General** tenia un interruptor **Mostra els anuncis** que els activava o desactivava tots alhora.

Des de la 7.3.0 aquest interruptor ja no hi és. Si estava desactivat, l'actualització desactiva tots els anuncis, perquè cap no comenci a mostrar-se: torna a activar els que vulguis.
